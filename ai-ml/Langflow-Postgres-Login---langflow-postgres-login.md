# Deploy Langflow (Postgres, Login) on Railway

Visual AI agent and RAG builder with Postgres and a private login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-postgres-login)

## About

Langflow is an open-source visual builder for AI agents, RAG pipelines and MCP servers: drag components onto a canvas, connect any model provider and vector store, then call your flows through an API. This template deploys a pinned Langflow with PostgreSQL, a volume and a password-protected admin account.

This template runs the official Langflow 1.14 image with Railway's PostgreSQL on the private network. Flows, users, API keys and messages are stored in Postgres, and files and caches on a volume, so nothing is lost on a redeploy. Login is required: an admin account is created on first start with a generated password, and the encryption key for stored credentials is generated once at deploy time. A health check (`/health_check`) makes sure each deploy is up before it goes live.

After deploying:

1. Open the Langflow service's **Variables** and copy `LANGFLOW_SUPERUSER_PASSWORD`.
2. Open the service's public URL and log in as `admin` with that password.
3. Add your model provider keys under **Settings > Global Variables**, then start from a template or a blank flow.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Langflow | `langflowai/langflow:1.14.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Langflow | 7860 | Port Langflow listens on. Leave as is. |
| `DO_NOT_TRACK` | Langflow | True | Turns off Langflow's usage telemetry. |
| `LANGFLOW_HOST` | Langflow | 0.0.0.0 | Address Langflow listens on. Leave as is. |
| `LANGFLOW_PORT` | Langflow | 7860 | Port Langflow listens on. Keep equal to PORT. |
| `LANGFLOW_SUPERUSER` | Langflow | admin | Username of the admin account. |
| `LANGFLOW_AUTO_LOGIN` | Langflow | (secret) | False requires a login. True lets anyone with the URL in. |
| `LANGFLOW_CONFIG_DIR` | Langflow | /app/data | Folder on the volume for Langflow's files and cache. Leave as is. |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | Encrypts stored API keys and signs logins. Don't change it after deploying. |
| `LANGFLOW_DATABASE_URL` | Langflow | - | Postgres connection, taken from the Postgres service (private network). |
| `LANGFLOW_NEW_USER_IS_ACTIVE` | Langflow | False | New sign-ups stay inactive until the admin approves them. |
| `LANGFLOW_SUPERUSER_PASSWORD` | Langflow | (secret) | Password of the admin account. Generated at deploy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-postgres-login)
