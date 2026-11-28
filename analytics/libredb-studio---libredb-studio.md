# Deploy libredb-studio on Railway

Open-source web-based SQL & NoSQL IDE with AI-powered query assistance

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/libredb-studio)

## About

LibreDB Studio is an open-source, web-based SQL IDE for cloud-native teams. Query PostgreSQL, MySQL, SQLite, Oracle, SQL Server, MongoDB, and Redis from your browser — with AI-powered query assistance (natural-language-to-SQL, explain, and fix), an ERD viewer, schema diff, and a data profiler. No desktop client required.

Hosting LibreDB Studio means running a single stateless Next.js container that serves the web IDE and proxies queries to the databases you connect to. This template runs the prebuilt `ghcr.io/libredb/libredb-studio` image on port 3000 with a healthcheck at `/api/db/health` — no build step required. Saved connections and settings are persisted with SQLite on an attached Railway volume (`/app/data`), so they survive restarts and redeploys. Authentication is JWT-based; a strong `JWT_SECRET` and admin/user passwords are auto-generated per deploy. Optional add-ons — AI providers (Gemini, OpenAI, Ollama, custom), OIDC SSO, or a PostgreSQL storage backend — are enabled later via environment variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| libredb-studio | `ghcr.io/libredb/libredb-studio:1.3.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the app listens on. Must match the HTTP Proxy Port. Leave as 3000 |
| `LLM_MODEL` | - | AI model name; provider default used if empty (e.g. gpt-4o-mini, llama3.1) |
| `JWT_SECRET` | (secret) | Secret key used to sign login session tokens. Auto-generated — keep it |
| `OIDC_SCOPE` | - | OIDC scopes. Defaults to 'openid profile email' if empty |
| `USER_EMAIL` | user@libredb.org | Login email for the standard, query-only account |
| `ADMIN_EMAIL` | admin@libredb.org | Login email for the ADMIN account (full access incl. maintenance tools) |
| `LLM_API_KEY` | (secret) | API key for the chosen AI provider (Gemini/OpenAI). Not needed for a local Ollama |
| `LLM_API_URL` | - | Base URL for ollama/custom AI providers only. Not needed for gemini/openai |
| `OIDC_ISSUER` | - | OIDC issuer URL for SSO. Required when NEXT_PUBLIC_AUTH_PROVIDER=oidc |
| `LLM_PROVIDER` | - | Optional AI query assistance: gemini \| openai \| ollama \| custom. Omit to keep AI off. |
| `USER_PASSWORD` | (secret) | Password for the standard user. Auto-generated; find it in Variables after deploy |
| `ADMIN_PASSWORD` | (secret) | Password for the admin account. Auto-generated; find it in Variables after deploy |
| `OIDC_CLIENT_ID` | - | OIDC application client ID (SSO) |
| `OIDC_ROLE_CLAIM` | - | `realm_access.roles` > Claim path holding user roles, used for admin mapping |
| `LLM_MODEL_EFFORT` | - | Reasoning effort for the openai provider only: none | minimal | low | medium | high | xhigh | max. Which values a model takes is the model's own. Omit for the model's default. |
| `OIDC_ADMIN_ROLES` | - | Comma-separated role values mapped to admin. Defaults to 'admin' |
| `STORAGE_PROVIDER` | sqlite | Where saved connections & settings live: 'sqlite' (on the volume) or 'postgres' (multi-node) |
| `ADMIN_TOTP_SECRET` | (secret) | Optional second factor for the admin account, as a base32 shared secret. It must be at least 128 bits or the app refuses every login with 503; generate one with: openssl rand 20 | base32. Leave it   unset for password-only sign-in. |
| `OIDC_CLIENT_SECRET` | (secret) | OIDC application client secret (SSO) |
| `STORAGE_SQLITE_PATH` | /app/data/libredb-storage.db | SQLite file path on the mounted volume (/app/data). Keep the default. |
| `ADMIN_PASSWORD_RESET` | (secret) | Set it to true for one redeploy to make the stored admin password match ADMIN_PASSWORD, then remove it. Set the new password first, in this or an earlier redeploy. It also clears that account's   passkeys, ends its other sessions, and sets its second factor from ADMIN_TOTP_SECRET, or clears the factor when that variable is unset. |
| `STORAGE_POSTGRES_URL` | - | `postgresql://user:pass@host:5432/db` > PostgreSQL URL for multi-node storage. Also set STORAGE_PROVIDER=postgres |
| `NEXT_PUBLIC_AUTH_PROVIDER` | local | Auth mode: 'local' (email/password). Set 'oidc' for SSO (needs the OIDC_* optional vars) |

## Configuration

- **Healthcheck:** `/api/db/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/libredb-studio)
