# Deploy OpenConnector + Postgres on Railway

Deploy this application on Railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openconnector-postgres)

## About

OpenConnector is an open-source auth gateway between AI agents and SaaS APIs.
You connect accounts once (OAuth or API keys) and your agents call more than
1500 providers, including GitHub, Gmail, Slack, Notion and Linear, through MCP,
plain HTTP, an SDK, a CLI or OpenAPI, without ever seeing the raw credentials.

This template runs the official `ghcr.io/oomol-lab/open-connector:latest`
image, which upstream moves only on stable releases, next to a PostgreSQL
database. Connections, encrypted
credentials, OAuth app settings, runtime tokens and the action audit log all
live in Postgres, so redeploys and upgrades keep your data. Database migrations
run automatically before every start.

Every secret is generated per deploy: the encryption key for stored
credentials, the admin token for the web console, and a runtime token for
agents. Nothing is reachable anonymously.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenConnector | `ghcr.io/oomol-lab/open-connector:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | OpenConnector | :: | - |
| `PORT` | OpenConnector | 3000 | - |
| `OOMOL_CONNECT_ORIGIN` | OpenConnector | - | Public origin used to build OAuth redirect URLs. Change it if you add a custom domain. |
| `OOMOL_CONNECT_DATA_DIR` | OpenConnector | /app/data | - |
| `OOMOL_CONNECT_ADMIN_TOKEN` | OpenConnector | (secret) | Paste this into the web console to sign in. Also the bearer token for /api and /docs. |
| `OOMOL_CONNECT_RUNTIME_TOKEN` | OpenConnector | (secret) | Bootstrap bearer token for /v1 and /mcp. Without any runtime token those endpoints are open to anyone. |
| `OOMOL_CONNECT_ENCRYPTION_KEY` | OpenConnector | - | Encrypts stored credentials and OAuth config. Back it up: if lost, stored credentials cannot be recovered. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c "cd /app && node scripts/runtime-data.ts migrate && exec node src/server/index.ts"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openconnector-postgres)
