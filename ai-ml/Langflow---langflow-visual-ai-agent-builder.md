# Deploy Langflow on Railway

Visual builder for AI agents, RAG flows and MCP servers, with Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-visual-ai-agent-builder)

## About

Langflow is an open-source visual builder for AI agents and LLM workflows. You build flows by connecting components on a canvas: models from any major provider, vector stores and tools. Each flow you build can be called as a REST API or used as a tool on an MCP server. This template runs Langflow with PostgreSQL, sign-in required from the first boot and your superuser password generated for you, on a pinned Langflow release tested together with its database.

Langflow runs as one container next to a PostgreSQL database. Your flows, users, API keys and encrypted global variables live in PostgreSQL; uploaded files, knowledge bases and Langflow's encryption key live on a persistent volume, so everything survives redeploys. Public sign-up is off, login cookies are HTTPS-only and browser API calls are limited to your own domain. You sign in as the superuser and start building. Model provider keys go in Langflow's own settings after you sign in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6` | Database |
| Langflow | `langflowai/langflow:1.13.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | [Do not change] Name of the database. |
| `DATABASE_URL` | Postgres | - | [Do not change] Private connection string, used by Langflow. |
| `POSTGRES_USER` | Postgres | (secret) | [Do not change] Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection string, for backups and outside clients. |
| `PORT` | Langflow | 7860 | [Do not change] Port Langflow listens on. |
| `LANGFLOW_PORT` | Langflow | - | [Do not change] Port Langflow listens on, as Langflow reads it. |
| `LANGFLOW_SUPERUSER` | Langflow | langflow | Username of the superuser account. |
| `LANGFLOW_AUTO_LOGIN` | Langflow | (secret) | [Do not change] Requires everyone to sign in. |
| `LANGFLOW_CONFIG_DIR` | Langflow | /app/langflow | [Do not change] Folder on the volume for uploads, knowledge bases and the encryption key file. |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | [Do not change] Encrypts stored API keys and global variables. |
| `LANGFLOW_CORS_ORIGINS` | Langflow | - | Web addresses allowed to call the API from a browser. Add your custom domain here, comma-separated. |
| `LANGFLOW_DATABASE_URL` | Langflow | - | [Do not change] Connection string to the bundled Postgres. |
| `LANGFLOW_ACCESS_SECURE` | Langflow | true | [Do not change] Marks the login cookie HTTPS-only. |
| `LANGFLOW_ENABLE_SIGNUP` | Langflow | false | Allows anyone to register an account when true. |
| `LANGFLOW_REFRESH_SECURE` | Langflow | true | [Do not change] Marks the login refresh cookie HTTPS-only. |
| `LANGFLOW_SUPERUSER_PASSWORD` | Langflow | (secret) | Password of the superuser account, set when the account is first created. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/langflow`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-visual-ai-agent-builder)
