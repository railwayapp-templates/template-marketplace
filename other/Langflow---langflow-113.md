# Deploy Langflow on Railway

Visual builder for LangChain AI workflows: Langflow + Postgres, with auth.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-113)

## About

[Langflow](https://www.langflow.org) is an open-source, visual builder for AI and agent workflows. You wire up prompts, models, retrievers, and tools on a drag-and-drop canvas, then expose any flow as an API. This template runs Langflow with a PostgreSQL database so your flows, components, and users persist.

Hosting Langflow means running its web application and connecting it to a database. On SQLite (the default) everything lives in a single file on the local disk, which is wiped on every redeploy — so a production deployment needs an external Postgres and persistent storage for uploaded files and custom components. Langflow also ships with open "auto login" by default, meaning anyone with the URL can edit your flows. This template wires Postgres for persistence, puts uploaded files and cache on a volume, and turns on real authentication with an admin account created for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Langflow | `langflowai/langflow:1.13.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Langflow | 7860 | Port Langflow listens on. Leave as is. |
| `LANGFLOW_HOST` | Langflow | 0.0.0.0 | Listen on all interfaces. Leave as is. |
| `LANGFLOW_PORT` | Langflow | - | Binds Langflow to the Railway-assigned port. |
| `LANGFLOW_LOG_LEVEL` | Langflow | info | Log verbosity (info, debug, warning). |
| `LANGFLOW_SUPERUSER` | Langflow | admin@example.com | Email of the first admin, created on first boot. Change it, then log in. |
| `LANGFLOW_AUTO_LOGIN` | Langflow | (secret) | Require login instead of an open instance. Recommended. |
| `LANGFLOW_CONFIG_DIR` | Langflow | /app/langflow | Where uploaded files, components and cache live. On the persistent volume. |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | Encrypts stored credentials and API keys. Generated for you — keep it private. |
| `LANGFLOW_DATABASE_URL` | Langflow | - | Postgres connection (private network). Flows and users persist here. |
| `LANGFLOW_SUPERUSER_PASSWORD` | Langflow | (secret) | Password of the first admin. Copy it from this tab to log in. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database |
| `PGPRIVATEHOST` | Postgres | - | Railway Private Domain |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PRIVATE_URL` | Postgres | - | URL to connect to Postgres database |

## Configuration

- **Start command:** `python -m langflow run --host 0.0.0.0`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/langflow`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/langflow-113)
