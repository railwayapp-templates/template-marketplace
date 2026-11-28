# Deploy Kept on Railway

Home inventory: where everything is, with photos, QR labels, AI and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kept)

## About

Kept is a self-hosted home inventory: everything you own, where it is, what it cost, its warranty and its manuals. Rooms, shelves and boxes nest as deep as you like, printable QR labels link a box to its contents, and a built-in AI assistant and MCP server answer "where did I put the drill?" from your own data.

Kept runs as one Node.js service (web app, API, background jobs and the MCP server) backed by PostgreSQL with the pgvector extension. This template deploys the official `ghcr.io/keptinventory/kept` image pinned to v1.14.7 and a pgvector Postgres 18 database, with everything wired over Railway's private network. Database migrations run automatically on every boot before the server starts. Photos and attachments are stored on a Railway volume.

Nothing to fill in at deploy time: the four database passwords, both encryption keys and the first-run setup code are generated for your deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kept | `ghcr.io/keptinventory/kept:1.14.7` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg18-bookworm` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Kept | 8080 | Pins Railway's injected PORT so the healthcheck probes the right port. |
| `KEPT_PORT` | Kept | 8080 | Port Kept listens on and the public domain targets. |
| `KEPT_CONFIG_DIR` | Kept | /data/config | Where Kept keeps generated config. On the volume so it survives redeploys. |
| `KEPT_PUBLIC_URL` | Kept | - | The address people open Kept at; links and label QR codes are built from it. Change it if you add a custom domain. |
| `KEPT_SECRET_KEY` | Kept | (secret) | Encrypts stored secrets (AI provider keys, backup settings). Back it up; lose it and those values are unreadable. |
| `KEPT_SETUP_CODE` | Kept | - | First-run setup code. Open your Kept URL and enter it to create the admin account. |
| `KEPT_AUTH_SECRET` | Kept | (secret) | Signs sessions and tokens. Changing it signs everyone out. |
| `KEPT_DATABASE_URL` | Kept | - | Request login (row-level security applies). |
| `KEPT_TRUSTED_PROXIES` | Kept | 100.64.0.0/10 | Railway's edge proxy range, so Kept sees each visitor's real address for rate limiting. |
| `KEPT_AUTH_DATABASE_URL` | Kept | - | Authentication login. |
| `KEPT_OWNER_DATABASE_URL` | Kept | - | Schema owner login, used by migrations and backups. |
| `KEPT_SYSTEM_DATABASE_URL` | Kept | - | Background jobs login. |
| `POSTGRES_DB` | Postgres | kept | Database Kept uses. |
| `KEPT_INIT_SQL` | Postgres | - | Creates Kept's four database logins and extensions on the first boot of an empty database (upstream docker/initdb-prod/01-roles.sh). Ignored afterwards. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password. Kept never uses it. |
| `KEPT_DB_APP_PASSWORD` | Postgres | (secret) | Password of kept_app. Set once at first boot. |
| `KEPT_DB_AUTH_PASSWORD` | Postgres | (secret) | Password of kept_auth. Set once at first boot. |
| `KEPT_DB_OWNER_PASSWORD` | Postgres | (secret) | Password of kept_owner (schema owner). Set once at first boot; changing it later breaks the connection. |
| `KEPT_DB_SYSTEM_PASSWORD` | Postgres | (secret) | Password of kept_system. Set once at first boot. |

## Configuration

- **Start command:** `/bin/sh -c "until kept migrate; do echo kept migrate failed, retrying in 5s; sleep 5; done; exec node --import /app/apps/server/dist/observability/tracing.js /app/apps/server/dist/main.js"`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "mkdir -p /docker-entrypoint-initdb.d && printenv KEPT_INIT_SQL > /docker-entrypoint-initdb.d/01-kept-roles.sql && exec docker-entrypoint.sh postgres"`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/kept)
