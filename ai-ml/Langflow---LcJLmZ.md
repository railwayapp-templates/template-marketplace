# Deploy Langflow on Railway

Drag-and-drop interface for building AI-powered agents and workflows.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/LcJLmZ)

## About

Langflow is an open-source visual platform for building, testing, and deploying AI workflows and agents. It provides a drag-and-drop canvas for connecting LLMs, prompts, memory, tools, vector databases, and APIs into production-ready pipelines — no coding required to prototype, coding-friendly when you need it.

Langflow is a Python application served via Docker. This Railway template deploys the official Docker image, alongside a Railway-provisioned PostgreSQL service for production-grade storage. Langflow is available on a Railway-provided HTTPS domain immediately after deployment. Sign in as admin, using the generated LANGFLOW_SUPERUSER_PASSWORD from the Langflow service's Variables. Langflow uses about 2 GB of RAM once running, so it needs the Hobby plan or higher; the Trial (1 GB) and Free (0.5 GB) plans don't have enough memory.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Langflow | `langflowai/langflow:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Langflow | 7860 | Port Langflow listens on. |
| `LANGFLOW_PORT` | Langflow | - | Langflow server port, follows PORT. |
| `LANGFLOW_LOG_LEVEL` | Langflow | info | Log verbosity (info, debug, warning). |
| `LANGFLOW_SUPERUSER` | Langflow | admin | Admin username for the Langflow login (Langflow 1.13+ requires a superuser) |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | Secret key for encrypting stored credentials, generated at deploy. |
| `LANGFLOW_DATABASE_URL` | Langflow | - | Postgres connection for Langflow, over Railway's private network. |
| `LANGFLOW_SUPERUSER_PASSWORD` | Langflow | (secret) | Admin password, generated at deploy. Find it in this service's Variables to sign in. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database |
| `PGPRIVATEHOST` | Postgres | - | Railway Private Domain |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PRIVATE_URL` | Postgres | - | URL to connect to Postgres database |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/LcJLmZ)
