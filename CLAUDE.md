# SonarQube DB Migration Auto-Updater

Automation that detects when a SonarQube instance needs a database migration after a
version upgrade, triggers the migration, polls until it finishes, and reports every step
to Slack. Implemented as an **n8n workflow** triggered by a cron job on the SonarQube host.

This repo is **safe to publish**: no secrets are committed. Real values live in a
gitignored `.env` and in n8n's encrypted credential store (see "Secrets" below).

## Repo contents

| File | Purpose | Committed? |
|---|---|---|
| `sonarqube-db-migration.workflow.json` | Re-importable workflow (Config URLs are `<<PLACEHOLDERS>>`; credentials are id/name references only) | ✅ yes |
| `.env.template` | Documents the keys needed in `.env` | ✅ yes |
| `.env` | Real secret values | ❌ gitignored |
| `.gitignore` | Keeps `.env` and deploy artifacts out of git | ✅ yes |
| `.mcp.json` | n8n MCP server config (uses `${N8N_API_KEY}` from env — no hardcoded key) | ✅ yes |
| `CLAUDE.md` | This file | ✅ yes |

## Secrets — how they're kept out of the repo

n8n stores **credentials encrypted in its own database**; an exported workflow only
references them as `{"id": ..., "name": ...}` — the secret is never in the JSON. So the
two tokens below are already absent from the committed file. The only values that *were*
inline (the two Config URLs) are replaced with placeholders.

`.env` (gitignored) is the source of truth for rebuilding n8n's state. Keys:

| Key | Goes into | Notes |
|---|---|---|
| `SONAR_BASE_URL` | n8n **Config** node (`sonarBaseUrl`) | e.g. `http://sonarqube-host:9000`, no trailing slash |
| `SLACK_WEBHOOK_URL` | n8n **Config** node (`slackWebhookUrl`) | Slack Incoming Webhook |
| `SONAR_ADMIN_TOKEN` | n8n credential **SonarQube Admin Token** (`httpBasicAuth`) | token = Basic-auth **username**, password empty |
| `WEBHOOK_TOKEN` | n8n credential **SonarQube Webhook Token** (`httpHeaderAuth`) | header `X-Webhook-Token`; rotate with `openssl rand -hex 24` |

There is **no "scrub before commit" step** — the committed JSON always carries
placeholders. Just never commit a raw live re-export (if you re-export, re-apply the
placeholders, or save it as the gitignored `deploy.workflow.json`).

## Live instance (current deployment)

| Thing | Value |
|---|---|
| n8n | https://your-n8n-host (API `/api/v1`; key in env `N8N_API_KEY`) |
| Workflow id | `REDACTED-WORKFLOW-ID` ("SonarQube DB Migration Auto-Updater", active) |
| Credential ids | `` (SonarQube Admin Token), `` (SonarQube Webhook Token) |
| SonarQube | see `SONAR_BASE_URL` in `.env` (host timezone America/New_York) |
| Webhook | `POST https://your-n8n-host/webhook/sonarqube-migrate`, header `X-Webhook-Token` |

## How it runs

1. Host cron `5 0 * * 4 /docker/sonar/update.sh` upgrades the SonarQube container
   (stop / rm / `docker pull sonarqube:community` / `docker run ... -p 9010:9010 ...`).
2. Host cron `20 0 * * 4 /docker/sonar/updateDb.sh` (15 min later, after boot) calls the
   n8n webhook with the auth header. The 15-min buffer covers container boot, so the
   workflow can check status once; n8n timezone is irrelevant since cron drives timing.
3. The workflow checks `/api/system/status` once and branches:
   - `DB_MIGRATION_NEEDED` → ⚠️ Slack → `POST /api/system/migrate_db` → **poll loop**
     (Wait 30s → re-check, bounded to 60 tries ≈ 30 min via `$runIndex`) →
     ✅ `UP` / ❌ `DOWN` / ⏱️ timeout Slack message.
   - `UP` → ℹ️ "no migration needed" Slack message.
   - anything else / unreachable → ❓ "unexpected status" Slack message.

Slack messages are the only signal — a silent Thursday means the cron/webhook didn't fire.

### `/docker/sonar/updateDb.sh`
```bash
#!/bin/bash
curl -fsS -X POST https://your-n8n-host/webhook/sonarqube-migrate \
  -H "X-Webhook-Token: ${WEBHOOK_TOKEN}" \
  >/dev/null 2>&1 || true
```
Put the real token in the script (or source it from a root-only env file). `chmod +x`.

### Manual smoke test
```bash
curl -X POST https://your-n8n-host/webhook/sonarqube-migrate -H "X-Webhook-Token: <WEBHOOK_TOKEN>"
# 200 {"message":"Workflow was started"}  |  403 "Authorization data is wrong!" without the token
```

## Restoring / rebuilding from this repo

1. `cp .env.template .env` and fill in the four values.
2. In n8n, create the two credentials from `.env`:
   - `SonarQube Admin Token` (`httpBasicAuth`): user = `SONAR_ADMIN_TOKEN`, password empty.
   - `SonarQube Webhook Token` (`httpHeaderAuth`): name = `X-Webhook-Token`, value = `WEBHOOK_TOKEN`.
3. Import `sonarqube-db-migration.workflow.json`. When prompted, map the two credential
   pickers (Webhook node, and the HTTP Request nodes) to the credentials from step 2.
4. Open the **Config** node and set `sonarBaseUrl` = `SONAR_BASE_URL`, `slackWebhookUrl` =
   `SLACK_WEBHOOK_URL` (replacing the `<<...>>` placeholders).
5. Activate the workflow, then run the manual smoke test above.

### n8n API gotchas (when editing via the MCP tools)
- This instance **rejects** `n8n_update_partial_workflow` and the `activateWorkflow` op with
  *"request/body must NOT have additional properties."* Use `n8n_update_full_workflow`
  (requires `name` + full `nodes`/`connections`) for edits.
- Activate via REST API instead:
  `curl -X POST "$N8N_API_URL/workflows/<id>/activate" -H "X-N8N-API-KEY: $N8N_API_KEY"`
- In expression `jsonBody` fields: **no `${}` template literals** (validator rejects them) —
  use string concatenation. For newlines, write `\\n` in the API payload so the stored
  expression holds the escape `\n`; a literal newline breaks the JS string at runtime.
- Switch nodes legitimately have multiple `main` outputs; validator warnings about
  "error output connections" and "URL missing protocol" (URL starts with an expression)
  are false positives.

## SonarQube status reference
`STARTING` · `UP` · `DOWN` · `RESTARTING` · `DB_MIGRATION_NEEDED` · `DB_MIGRATION_RUNNING`.
A version upgrade that changes the schema leaves the instance in `DB_MIGRATION_NEEDED`
(maintenance mode) until `migrate_db` is called.
