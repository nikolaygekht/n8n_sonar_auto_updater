# SonarQube DB Migration Auto-Updater

An [n8n](https://n8n.io) workflow that automatically performs the **database migration**
SonarQube requires after a version upgrade, and reports the result to **Slack**.

When you upgrade SonarQube (e.g. pull a newer `sonarqube:community` image and restart the
container), the new version often can't serve requests until its database schema is
migrated. The instance comes up in maintenance mode reporting `DB_MIGRATION_NEEDED` and
waits for an admin to trigger the migration. This automation does that for you and tells
you in Slack whether it worked.

## What it does

On each run it calls SonarQube's [system API](https://next.sonarqube.com/sonarqube/web_api/api/system)
and acts on the reported status:

| SonarQube status | Action | Slack message |
|---|---|---|
| `DB_MIGRATION_NEEDED` | `POST /api/system/migrate_db`, then poll until done | ⚠️ started → ✅ complete / ❌ failed / ⏱️ timeout |
| `UP` | nothing — already healthy | ℹ️ no migration needed |
| anything else / unreachable | nothing | ❓ unexpected status |

```mermaid
flowchart TD
    T([Trigger: webhook / manual]) --> C[Config]
    C --> CS[Check Status]
    CS --> SR{Status Router}

    SR -->|DB_MIGRATION_NEEDED| A["⚠️ Slack: migration alert"]
    SR -->|UP| N["ℹ️ Slack: no migration needed"]
    SR -->|other / unreachable| U["❓ Slack: unexpected status"]

    A --> M[POST migrate_db]
    M --> W[Wait 30s]
    W --> PS[Poll Status]
    PS --> RR{Migration Result Router}

    RR -->|still running| W
    RR -->|UP| OK["✅ Slack: migration complete"]
    RR -->|DOWN| F["❌ Slack: migration failed"]
    RR -->|"> 60 polls (~30 min)"| TO["⏱️ Slack: timeout"]
```

The polling loop is bounded to ~30 minutes (60 checks × 30 s) so it can never loop forever.

## Repository layout

| File | Purpose |
|---|---|
| `sonarqube-db-migration.workflow.json` | The n8n workflow, importable. Config URLs are `<<PLACEHOLDERS>>`; credentials are referenced by name only — **no secrets**. |
| `.env.template` | Lists the values you must supply. Copy to `.env`. |
| `.gitignore` | Keeps `.env` and local artifacts out of git. |
| `.mcp.json` | Optional: lets Claude Code manage this workflow via the n8n MCP server. |
| `CLAUDE.md` | Maintainer/agent notes and restore steps. |

## Prerequisites

- A running **n8n** instance.
- A **SonarQube** instance and an **admin user token**
  (SonarQube → *My Account → Security → Generate Token*, type *User*).
- A **Slack Incoming Webhook** URL
  (Slack → *Apps → Incoming Webhooks → Add to a channel*).
- **Network connectivity, in both directions:**
  - **n8n must reach SonarQube's API** — the workflow polls `/api/system/status` and
    calls `/api/system/migrate_db`. This is the main requirement (e.g. n8n and SonarQube
    on the same LAN/VPN, or SonarQube exposed to n8n).
  - **Whatever triggers the workflow must reach the n8n webhook URL** — e.g. the cron job
    on the SonarQube host curls `https://<your-n8n-host>/webhook/sonarqube-migrate`.

## Setup

### 1. Configure secrets locally

```bash
cp .env.template .env
# edit .env and fill in the values
```

`.env` is gitignored — it never gets committed. It holds:

| Key | Used for |
|---|---|
| `N8N_BASE_URL` | your n8n instance base URL; webhook = `N8N_BASE_URL/webhook/sonarqube-migrate` |
| `SONAR_BASE_URL` | SonarQube base URL, e.g. `http://sonarqube-host:9000` (no trailing slash) |
| `SLACK_WEBHOOK_URL` | Slack Incoming Webhook URL |
| `SONAR_ADMIN_TOKEN` | SonarQube admin token |
| `WEBHOOK_TOKEN` | shared secret for the n8n webhook header (generate: `openssl rand -hex 24`) |

### 2. Create the two n8n credentials

In n8n → **Credentials → New**:

- **SonarQube Admin Token** — type **Basic Auth** (`httpBasicAuth`).
  SonarQube token auth uses the token as the **username** with an **empty password**:
  set *User* = `SONAR_ADMIN_TOKEN`, *Password* = (blank).
- **SonarQube Webhook Token** — type **Header Auth** (`httpHeaderAuth`).
  *Name* = `X-Webhook-Token`, *Value* = `WEBHOOK_TOKEN`.

### 3. Import and configure the workflow

1. n8n → **Workflows → Import from File** → `sonarqube-db-migration.workflow.json`.
2. When prompted, map the credential pickers:
   - **Webhook** node → *SonarQube Webhook Token*.
   - **Check Status / Migrate DB / Poll Status** nodes → *SonarQube Admin Token*.
3. Open the **Config** node and replace the placeholders:
   - `sonarBaseUrl` = `SONAR_BASE_URL`
   - `slackWebhookUrl` = `SLACK_WEBHOOK_URL`
4. **Activate** the workflow (top-right toggle).

### 4. Trigger it from your upgrade routine

The intended pattern: run the migration check a few minutes **after** your SonarQube
upgrade, so the new container has time to boot. With cron, for example:

```cron
# Upgrade SonarQube at 00:05 on Thursdays
5 0 * * 4 /docker/sonar/update.sh
# Run the migration check 15 minutes later
20 0 * * 4 /docker/sonar/updateDb.sh
```

`/docker/sonar/updateDb.sh`:
```bash
#!/bin/bash
curl -fsS -X POST https://<your-n8n-host>/webhook/sonarqube-migrate \
  -H "X-Webhook-Token: <WEBHOOK_TOKEN>" \
  >/dev/null 2>&1 || true
```
```bash
chmod +x /docker/sonar/updateDb.sh
```

The 15-minute gap absorbs container start-up time, so the workflow only needs a single
status check. Because cron on the SonarQube host drives the timing, the n8n instance's
timezone is irrelevant.

## Usage

Trigger manually (smoke test):
```bash
curl -X POST https://<your-n8n-host>/webhook/sonarqube-migrate \
  -H "X-Webhook-Token: <WEBHOOK_TOKEN>"
# → 200 {"message":"Workflow was started"}
# Without/wrong token → 403 "Authorization data is wrong!"
```

You can also open the workflow in n8n and use the **manual trigger** ("When clicking
Test"). Watch results in **Executions**, and you'll get the Slack message either way.

## Managing the workflow with Claude Code (optional)

`.mcp.json` wires up the [n8n MCP server](https://github.com/czlonkowski/n8n-mcp) so an
agent (e.g. Claude Code) can read, edit, validate, and run this workflow. It expects your
n8n API key in the environment variable **`N8N_API_KEY`** (the file references
`${N8N_API_KEY}`, so the key itself is never written to disk):

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "N8N_API_URL": "https://<your-n8n-host>/api/v1",
        "N8N_API_KEY": "${N8N_API_KEY}"
      }
    }
  }
}
```

### Obtaining `N8N_API_KEY`

1. In n8n, go to **Settings → n8n API** (Settings → *API* on some versions).
2. Click **Create an API key**, give it a label, and copy the key — it's shown only once.
3. (Self-hosted) the public API must be enabled; it is by default. If it's off, set
   `N8N_PUBLIC_API_DISABLED=false` on the n8n server and restart.

### Setting it in your environment

The key is read from your shell environment, not committed anywhere.

**Linux / macOS (bash/zsh):**
```bash
export N8N_API_KEY="paste-your-key-here"
# persist it:
echo 'export N8N_API_KEY="paste-your-key-here"' >> ~/.bashrc   # or ~/.zshrc
```

**Windows (PowerShell):**
```powershell
$env:N8N_API_KEY = "paste-your-key-here"          # current session
setx N8N_API_KEY "paste-your-key-here"            # persist (new shells)
```

Also update `N8N_API_URL` in `.mcp.json` to point at your instance (`https://<your-n8n-host>/api/v1`).

> Treat the API key like a password — it grants full control of your n8n instance.
> If it leaks, revoke it in **Settings → n8n API** and create a new one.

## Security notes

- **No secrets in the repo.** Tokens live in n8n's encrypted credential store (the
  workflow JSON references them by name only); URLs live in your gitignored `.env`; the
  n8n API key lives in your shell environment.
- **The webhook is authenticated** with the `X-Webhook-Token` header; unauthenticated
  calls get `403`.
- Rotate `WEBHOOK_TOKEN` any time with `openssl rand -hex 24` — update the n8n
  *SonarQube Webhook Token* credential and your `updateDb.sh` to match.

## How a migration looks end to end

1. SonarQube is upgraded; the new container boots into `DB_MIGRATION_NEEDED`.
2. Cron fires the webhook → workflow sees `DB_MIGRATION_NEEDED` → posts ⚠️ to Slack →
   calls `migrate_db`.
3. The workflow polls every 30 s while SonarQube reports `DB_MIGRATION_RUNNING`.
4. SonarQube reaches `UP` → ✅ Slack confirmation. (Or ❌ on `DOWN`, ⏱️ if it exceeds the
   ~30-minute watch window.)
