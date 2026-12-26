# Deploy AI E2E Monitor (e2e.com) on Railway

Self-hosted AI synthetic monitor & E2E test runner powered by e2e.com

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-e2e-monitor-e2ecom)

## About

Self-hosted synthetic end-to-end browser monitoring powered by [`e2e`](https://e2e.com) and real headless Chromium. Write checks in plain English or TypeScript, run them on a cron schedule or after every deploy, inspect screenshots and traces, and get alerted on Slack, Discord, or any webhook when a critical flow breaks.

Deploying this template gives you a single always-on container running the dark-mode web dashboard, REST API, `croner` scheduler, and pre-installed headless Chromium — paired with PostgreSQL and a persistent `/data` volume for `e2e` replay caches and run artifacts. All ports, secrets, and private-network database references are wired automatically with **zero required fields** to fill in.

- **Optional AI keys with auto-detection:** Paste any one key (`OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or `AI_GATEWAY_API_KEY`) to write checks in plain English. Leave them all blank to run deterministic TypeScript checks with zero LLM cost.
- **Replay cache (~0 tokens on steady runs):** `e2e` caches resolved actions per check on `/data`, so scheduled runs replay directly against Chromium without calling the LLM unless the UI changes.
- **1-click sample check:** Click **Create Example Check** on first login to verify Chromium, Postgres, and the dashboard immediately.
- **Auto-updating image:** Built and smoke-tested automatically on every upstream `e2e` release and pushed to `ghcr.io/revido-llc/e2e-monitor:latest`. Redeploy anytime in Railway to pull the latest version.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| e2e-monitor | `ghcr.io/revido-llc/e2e-monitor:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_BASE_URL` | e2e-monitor | - | Public URL of this monitor instance, used for alert links. |
| `DATABASE_URL` | e2e-monitor | - | PostgreSQL connection string wired automatically over private networking. |
| `ADMIN_PASSWORD` | e2e-monitor | (secret) | Auto-generated admin password for signing in to the dashboard. |
| `OPENAI_API_KEY` | e2e-monitor | (secret) | Optional — OpenAI API key for plain-English AI checks. |
| `ANTHROPIC_API_KEY` | e2e-monitor | (secret) | Optional — Anthropic API key for plain-English AI checks. |
| `AI_GATEWAY_API_KEY` | e2e-monitor | (secret) | Optional — Vercel AI Gateway key for plain-English AI checks. |
| `OPENROUTER_API_KEY` | e2e-monitor | (secret) | Optional — OpenRouter API key for plain-English AI checks (paste any one AI key, or leave all blank for script checks). |
| `POSTGRES_DB` | Postgres | railway | Default database created on first boot. |
| `DATABASE_URL` | Postgres | - | Internal PostgreSQL connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Default PostgreSQL superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated password for PostgreSQL. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/ai-e2e-monitor-e2ecom)
