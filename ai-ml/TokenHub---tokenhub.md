# Deploy TokenHub on Railway

Enterprise LLM gateway: routing, quotas and usage for AI models

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tokenhub)

## About

[TokenHub](https://github.com/astaxie/TokenHub) is an open-source enterprise LLM gateway. It gives a company one private, OpenAI-compatible endpoint in front of many AI model providers, with routing and failover, per-team and per-key quotas, usage and cost tracking, audit logs and an admin console.

This template runs TokenHub from the official image as two services plus a database:

- **TokenHub**: the Go API and model gateway (`/v1/*`, `/api/*`, `/docs`), public domain on port 8080, with a volume at /app/data for installed plugins.
- **Console**: the Next.js admin console from the same image, public domain on port 3000. It talks to the TokenHub API from your browser.
- **Postgres**: Railway's PostgreSQL, used for all users, keys, routing config and usage records.
- **Generated secrets**: an admin password for the `admin` user, an admin API token and an encryption root key are generated for every deploy. Nothing ships with a known default password.
- **Auth**: every admin and gateway endpoint requires a login session, the admin token or a TokenHub API key.

**After deploy:**

1. Open the TokenHub service, Variables tab, and copy `TOKENHUB_BOOTSTRAP_ADMIN_PASSWORD`.
2. Open the Console service's public URL and sign in as `admin` with that password. Change the password under your profile afterwards.
3. In the console add a Provider and paste your upstream API key (OpenAI, Anthropic, Gemini, Azure, and many more). Keys are stored encrypted in Postgres.
4. Create a project and an API key, then point your OpenAI-compatible client at `https://YOUR-RAILWAY-DOMAIN/v1` (the TokenHub service domain).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Console | `ghcr.io/astaxie/tokenhub-backend:latest` | Web service |
| TokenHub | `ghcr.io/astaxie/tokenhub-backend:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Console | 3000 | Port the Railway domain targets. |
| `TOKENHUB_RUN_MODE` | Console | (secret) | This container runs only the admin console. |
| `TOKENHUB_API_BASE_URL` | Console | (secret) | Public API URL the browser console calls. |
| `TOKENHUB_FRONTEND_HOST` | Console | (secret) | Console bind address. |
| `TOKENHUB_FRONTEND_PORT` | Console | (secret) | Console listen port. |
| `PORT` | TokenHub | 8080 | Port the Railway domain targets. |
| `GOMEMLIMIT` | TokenHub | 1GiB | Go runtime soft memory target. |
| `TOKENHUB_ENV` | TokenHub | (secret) | Runtime environment. prod enforces strong secrets. |
| `TOKENHUB_RUN_MODE` | TokenHub | (secret) | This container runs only the Go API/gateway. |
| `TOKENHUB_HTTP_ADDR` | TokenHub | (secret) | Backend listen address. |
| `TOKENHUB_SEED_DEMO` | TokenHub | (secret) | Do not seed demo data. |
| `TOKENHUB_PLUGIN_DIR` | TokenHub | (secret) | Installed plugins persisted on the volume. |
| `TOKENHUB_SECRET_KEY` | TokenHub | (secret) | Generated encryption root key for stored provider credentials. Never change after first deploy. |
| `TOKENHUB_ADMIN_TOKEN` | TokenHub | (secret) | Generated admin API bearer token with full admin privileges. |
| `TOKENHUB_DATABASE_URL` | TokenHub | (secret) | PostgreSQL connection over Railway private network. |
| `TOKENHUB_MANAGED_UPDATES` | TokenHub | (secret) | In-app self-update disabled. Update by redeploying a newer image. |
| `TOKENHUB_PUBLIC_BASE_URL` | TokenHub | (secret) | Public API URL shown to users. |
| `TOKENHUB_CORS_ALLOWED_ORIGINS` | TokenHub | (secret) | Allows the admin console origin. |
| `TOKENHUB_BOOTSTRAP_ADMIN_PASSWORD` | TokenHub | (secret) | Generated initial password for the console user admin. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/readyz`
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/tokenhub)
