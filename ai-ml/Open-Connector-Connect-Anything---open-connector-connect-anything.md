# Deploy Open Connector (Connect Anything) on Railway

Auth gateway linking 1,700+ SaaS apps to AI agents via MCP, API and SDK.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-connector-connect-anything)

## About

OpenConnector is an open-source auth gateway that connects AI agents to 1,700+ SaaS providers through MCP, HTTP, an SDK, a CLI and OpenAPI. This community template runs OpenConnector v1.10.0 with PostgreSQL, a persistent volume, encrypted credential storage and token-protected console and agent endpoints.

OpenConnector keeps the OAuth tokens and API keys of the accounts you connect (GitHub, Gmail, Slack, Notion, HubSpot and many more) and lets agents call provider actions without ever seeing those secrets. Hosting it means one Node.js service on a public HTTPS domain, so OAuth providers can redirect back to it, plus a database for connections, tokens and run history. This template pins the official image by digest, runs the PostgreSQL migrations on boot and retries them while the database starts, encrypts stored credentials with a generated key, and protects both the admin console and the `/v1` and `/mcp` endpoints with generated tokens from the first second.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open Connector | [baranberkay96/open-connector-railway](https://github.com/baranberkay96/open-connector-railway) (branch: main) (root: /services/connector) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Open Connector | 3000 | Port OpenConnector listens on and Railway health-checks. |
| `OOMOL_CONNECT_ORIGIN` | Open Connector | - | Public URL used for OAuth redirect URLs. Change it when you add a custom domain. |
| `OOMOL_CONNECT_DATA_DIR` | Open Connector | /app/data | Volume path for transit files, upload staging and the SQLite fallback. |
| `OOMOL_CONNECT_ADMIN_TOKEN` | Open Connector | (secret) | Admin token for the web console, /api and /docs (16+ characters). Paste it into the console's unlock screen. |
| `OOMOL_CONNECT_DATABASE_URL` | Open Connector | - | PostgreSQL over Railway's private network. Leave empty to use SQLite on the volume instead. |
| `OOMOL_CONNECT_RUNTIME_TOKEN` | Open Connector | (secret) | Bootstrap bearer token for /v1 and /mcp callers (16+ characters). Per-agent tokens can be created in the console's Access tab. |
| `OOMOL_CONNECT_ENCRYPTION_KEY` | Open Connector | - | Encrypts stored credentials and OAuth settings. Keep a copy: if it changes or is lost, stored credentials cannot be read. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Tags:** open-connector, openconnector, mcp, mcp-server, ai-agents · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/open-connector-connect-anything)
