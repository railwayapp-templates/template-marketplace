# Deploy Rakazo on Railway

Grok Bot alternative for persistent AI teammates that do real work

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rakazo-2)

## About

Rakazo is an open-source, self-hosted platform for persistent AI teammates. Each bot keeps its own memory, routines, apps, and optional sandboxed computer, and works from the web, desktop, or mobile clients. Connect your own model provider and keep credentials and data on infrastructure you control.

Hosting Rakazo on Railway runs the API, background worker, and web client in one service backed by Railway-managed PostgreSQL. A persistent volume keeps bot workspaces, uploads, and artifacts across redeploys. The template uses `SANDBOX_PROVIDER=e2b`: it boots with no key at all — chat, memory, routines, and connected apps work — and adding an E2B key enables bot computers without any Railway token. A Railway-token alternative and other managed providers are supported too. The first start applies migrations, provisions a restricted runtime role, and creates the initial owner account. Railway supplies HTTPS and the domain, while the API stays on loopback behind the web proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Rakazo | [codestorm-official/rakazo](https://github.com/codestorm-official/rakazo) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Rakazo | 5173 | Required. Web port Railway probes and routes to. |
| `API_URL` | Rakazo | - | Required. Public base for OAuth callbacks and trusted origins. |
| `WEB_ORIGIN` | Rakazo | - | Required. Public web origin trusted by the API. |
| `E2B_API_KEY` | Rakazo | (secret) | Optional. Enables sandboxed computers through E2B; without it the product boots and bots chat without computer tools. |
| `OWNER_EMAIL` | Rakazo | owner@example.com | Required. Replace with your email; this is the only account created on first boot. |
| `RAKAZO_HOST` | Rakazo | - | Required. Host accepted by the web server. |
| `ENCRYPTION_KEY` | Rakazo | - | Required. Encrypts stored credentials and content; losing it loses access to encrypted data. |
| `OWNER_PASSWORD` | Rakazo | (secret) | Required. Generated first password (min 16 characters - enforced at bootstrap). Copy it from the Variables tab after deploy. |
| `BETTER_AUTH_URL` | Rakazo | - | Required. Public origin for auth callbacks and session cookies. |
| `SANDBOX_IDLE_MS` | Rakazo | 600000 | Optional. Stops idle computers after ten minutes when a sandbox provider is enabled. |
| `SANDBOX_PROVIDER` | Rakazo | e2b | Required. Managed sandbox provider. Boots without a key; add E2B_API_KEY (below) to enable bot computers. |
| `BETTER_AUTH_SECRET` | Rakazo | (secret) | Required. Session signing secret; keep stable. |
| `SCREEN_PROXY_SECRET` | Rakazo | (secret) | Required. Signs short-lived screen proxy capabilities. |
| `RAKAZO_ALLOWED_HOSTS` | Rakazo | healthcheck.railway.app | Required. Lets Railway health probes pass the web host check. |
| `POSTGRES_APP_PASSWORD` | Rakazo | (secret) | Required. Password for the restricted rakazo_app login; generated once per deploy. |
| `DATABASE_MIGRATION_URL` | Rakazo | - | Required. Owner connection used only for migrations, then removed from the process environment. |
| `SANDBOX_MAX_COMPUTERS_PER_USER` | Rakazo | (secret) | Optional. Caps each account at three live bot computers when a sandbox provider is enabled. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/rakazo-2)
