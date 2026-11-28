# Deploy Automatisch | (Just Updated) Zapier Alternative, Open-Source Workflow Automation, Admin Set at Boot on Railway

Automatisch open-source Zapier alternative for workflow automation, ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/automatisch-or-just-updated-zapier-alter)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the encryption key and the signing secrets are all generated, and the first admin is created at boot from variables, so nobody opens a setup page or keeps upstream's well-known default login. Automatisch is an open-source Zapier alternative: build multi-step workflows ("flows") that connect apps, with a visual editor, webhook triggers and a background worker.

This template runs four services: **Postgres** (flows, connections, execution history, on a volume), **Redis** (the job queue, on a volume), the **automatisch** web and API service, and a **worker** that runs the same image with `WORKER=true` and executes the flows. Postgres and Redis are private; only the web service has a public domain.

**No default login.** Upstream seeds `user@automatisch.io` with the password `sample` on first boot, which on a public URL is an open door. This template's image seeds the first admin from `ADMIN_EMAIL` (`admin@` plus the service domain) and `ADMIN_PASSWORD` (a generated secret) instead, and the upstream default login is rejected. Change the email or password in the app afterwards and the new values stay; the variables only matter on an empty database.

**What persists.** Flows, connections and execution history live in Postgres on a volume mounted at `/var/lib/postgresql`; the queue lives in Redis on a volume mounted at `/data`. Redeploys keep both, and the encryption key that protects stored connection credentials is a stable variable, so saved connections keep working.

**The API.** Automatisch's documented public REST API (`/api/v1`) is behind an enterprise licence upstream, so it answers `404` without a licence. The same internal API the web interface uses is available and works with the open-source image: log in with `POST /internal/api/v1/access-tokens` to get a token, then send it in the `Authorization` header. That is what the contract below uses.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `automatisch` service)
- Private URL: `http://automatisch.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD`, set on the `automatisch` service
- Auth: `POST /internal/api/v1/access-tokens` with JSON `{"email","password"}` returns `data.token`; send it as the `Authorization` header (no `Bearer` prefix). Without it every internal API call answers `401`
- Health: `GET /healthcheck` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2.1` | Database |
| automatisch | `ghcr.io/bon5co/automatisch-railway:0.15.0@sha256:4801ba4fd351432741f911a5e5a48db2dd49ca9e49daf0d9a18811d6187de06e` | Web service |
| worker | `ghcr.io/bon5co/automatisch-railway:0.15.0@sha256:4801ba4fd351432741f911a5e5a48db2dd49ca9e49daf0d9a18811d6187de06e` | Worker |
| postgres | `postgres:16` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `ADMIN_PASSWORD` | automatisch | (secret) |
| `APP_SECRET_KEY` | automatisch | (secret) |
| `REDIS_PASSWORD` | automatisch | (secret) |
| `POSTGRES_PASSWORD` | automatisch | (secret) |
| `WEBHOOK_SECRET_KEY` | automatisch | (secret) |
| `APP_SECRET_KEY` | worker | (secret) |
| `REDIS_PASSWORD` | worker | (secret) |
| `POSTGRES_PASSWORD` | worker | (secret) |
| `WEBHOOK_SECRET_KEY` | worker | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --maxmemory-policy noeviction'`
- **Volume:** `/data`
- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'export WORKER=true && exec /railway-entrypoint.sh'`
- **Volume:** `/var/lib/postgresql`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/automatisch-or-just-updated-zapier-alter)
