# Deploy Rakazo | Open Source Grok Bot Alternative on Railway

Grok Bot alternative: AI teammates with memory, routines and computers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rakazo-ai-teammates)

## About

Rakazo is an open-source, self-hosted alternative to Grok Bot: persistent AI teammates with their own memory, routines, apps and computer. Bring any model with your own key, and use it from the web, the desktop app, iPhone and Android, all talking to this one server.

This template runs the **official Rakazo image** (`ghcr.io/elie222/rakazo/app`, pinned to an exact release) next to PostgreSQL 18, with two volumes: one for the database and one for bot homes, agent sessions, uploads and pages.

It is set up the way upstream intends a server install to run:

- **Row-level security is on.** Migrations run as the database owner; the API, worker and web then connect as a separate `rakazo_app` login that row-level security binds. The owner connection is removed from the environment before any app process starts.
- **One private owner account, registration closed.** The first boot creates your account from `OWNER_EMAIL` and a generated `OWNER_PASSWORD`. Public sign-up stays closed on every start.
- **Only the web port is public.** The API listens on loopback behind the web server, PostgreSQL has no public endpoint, and every app process runs as the unprivileged `node` user.
- **Secrets are generated per deployment**: database passwords, the session secret, the encryption key and the screen-proxy secret. Content is encrypted at rest.
- **The version is pinned.** A redeploy never upgrades Rakazo under you; upgrading is a deliberate change of the image tag.

### Bot computers (optional, one variable)

Rakazo can give every bot a real computer: a browser, a terminal, files and a full desktop you can watch and take over. On Railway those computers are **Railway Sandboxes**, created in a separate, empty environment of this same project so they cannot reach the app's private database network. No third-party sandbox service or key is needed.

A template cannot create a Railway API token for you, so `RAILWAY_API_TOKEN` is **optional**:

- **Empty** (default): Rakazo starts with chat, memory, routines, pages and integrations, and computers are switched off. The deploy goes green on the first try.
- **Set**: create a token at railway.com/account/tokens (a workspace token for this workspace is best), paste it into `RAILWAY_API_TOKEN` on the Rakazo service and redeploy. Computers turn on; each user can run up to three, and an idle one is saved and stopped after ten minutes.

Never paste the token into a bot, a chat or a model setting.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:18.7-alpine` | Database |
| Rakazo | `ghcr.io/elie222/rakazo/app:v0.16.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | rakazo | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Owner login. Runs migrations only; the app itself connects as rakazo_app under row-level security. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Owner password, generated per deployment. Keep it stable: the cluster is initialised with it. |
| `PORT` | Rakazo | 5173 | Port of the web server (vite preview). The API stays on loopback 3100 behind it. |
| `API_URL` | Rakazo | - | Public origin used in webhook, inbound email and messaging callback URLs. |
| `DATA_DIR` | Rakazo | /data | Bot homes, agent sessions, uploads and pages. Lives on the attached volume. |
| `NODE_ENV` | Rakazo | production | Runtime mode. |
| `WEB_ORIGIN` | Rakazo | - | Public origin of the web app. |
| `OWNER_EMAIL` | Rakazo | admin@example.com | Login email of the single owner account created on first boot. Set your own before deploying, or change it later in account settings. |
| `RAKAZO_HOST` | Rakazo | - | Public host name the web server answers on. |
| `DATABASE_URL` | Rakazo | - | Runtime connection as rakazo_app (row-level security on). |
| `AGENT_RUNTIME` | Rakazo | pi | Agent runtime (upstream default). |
| `WAKEUP_DRIVER` | Rakazo | graphile | Routine and job scheduler, backed by Postgres. |
| `ENCRYPTION_KEY` | Rakazo | - | Encrypts stored credentials and content at rest. Never change it after the first boot, and back it up with the database. |
| `OWNER_PASSWORD` | Rakazo | (secret) | Initial owner password, generated per deployment. Read it here after deploy and change it in account settings; editing this later does not reset the account. |
| `BETTER_AUTH_URL` | Rakazo | - | Public origin used for sign-in. |
| `SANDBOX_IDLE_MS` | Rakazo | 600000 | An idle computer is saved and stopped after this many milliseconds (10 minutes). |
| `SANDBOX_PROVIDER` | Rakazo | railway | Where bot computers run. railway creates them as Railway Sandboxes in a separate, empty environment of this project. Switched to none automatically while RAILWAY_API_TOKEN is empty. |
| `BETTER_AUTH_SECRET` | Rakazo | (secret) | Session signing secret. |
| `SCREEN_PROXY_SECRET` | Rakazo | (secret) | Signs access to computer screens streamed through the web proxy. |
| `RAKAZO_ALLOWED_HOSTS` | Rakazo | healthcheck.railway.app | Extra Host headers the web server accepts besides RAKAZO_HOST; this one is Railway's healthcheck. |
| `POSTGRES_APP_PASSWORD` | Rakazo | (secret) | Password of rakazo_app, the runtime login row-level security applies to. Created and kept in sync on every boot. |
| `DATABASE_MIGRATION_URL` | Rakazo | - | Owner connection, used only for migrations at boot and removed from the environment before the app starts. |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | Rakazo | (secret) | Computers each user can create. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `bash -c 'set -e; install -d -m 750 -o node -g node /data; S=/tmp/rakazo-start.sh; if [ -n "$RAILWAY_API_TOKEN" ]; then cp infra/railway/start.sh $S; else export SANDBOX_PROVIDER=none; sed "s|^RAILWAY_ENVIRONMENT_ID=\$(node infra/railway/sandbox-environment.mjs)\$|RAILWAY_ENVIRONMENT_ID=|" infra/railway/start.sh > $S; if grep -q sandbox-environment.mjs $S; then echo "rakazo: start.sh changed upstream, cannot run without RAILWAY_API_TOKEN" >&2; exit 1; fi; echo "rakazo: RAILWAY_API_TOKEN is empty, computers are off until it is set"; fi; chmod 755 $S; exec setpriv --reuid=node --regid=node --init-groups env HOME=/home/node bash $S'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/rakazo-ai-teammates)
