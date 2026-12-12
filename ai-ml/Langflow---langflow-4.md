# Deploy Langflow on Railway

Langflow AI agent builder with login, Postgres and pinned version

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-4)

## About

Langflow is an open-source visual builder for AI applications. You connect LLMs, prompts, vector stores, tools and agents on a canvas, test them in the playground, and run them as a REST API, an MCP server for Claude, Cursor and other clients, or an embedded chat on your site. It works with OpenAI, Anthropic, Google, Ollama and many other providers.

Langflow is a Python web app that stores flows, users and credentials in a database and keeps uploaded files and caches on disk. In production it needs PostgreSQL, a persistent volume, a fixed secret key so saved credentials stay readable after restarts, and a login so strangers can't run code or spend your API credits.

This template deploys Langflow with PostgreSQL over Railway's private network, a volume for files, a generated secret key and admin password, and a pinned, tested version.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| langflow | `langflowai/langflow:1.13.5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | langflow | 7860 | Port Langflow listens on |
| `DO_NOT_TRACK` | langflow | true | Turn off Langflow's usage telemetry |
| `LANGFLOW_HOST` | langflow | 0.0.0.0 | Listen on all interfaces |
| `LANGFLOW_PORT` | langflow | - | Same as PORT |
| `LANGFLOW_WORKERS` | langflow | 1 | Worker processes. More handle more parallel runs but use more memory |
| `LANGFUSE_BASE_URL` | langflow | - | Optional. Langfuse URL for tracing every flow run, for example our Langfuse v4 template or https://cloud.langfuse.com |
| `LANGFLOW_LOG_LEVEL` | langflow | info | Log level |
| `LANGFLOW_SUPERUSER` | langflow | admin | Admin username |
| `LANGFLOW_AUTO_LOGIN` | langflow | (secret) | Require a login. true would let anyone with the URL in as admin |
| `LANGFLOW_CONFIG_DIR` | langflow | /app/langflow | Uploaded files, cache and logs, on the volume |
| `LANGFLOW_SECRET_KEY` | langflow | (secret) | Signs logins and encrypts stored API keys (generated). Never change after first deploy, or saved keys can't be decrypted |
| `LANGFUSE_PUBLIC_KEY` | langflow | - | Optional. Langfuse project public key |
| `LANGFUSE_SECRET_KEY` | langflow | (secret) | Optional. Langfuse project secret key |
| `LANGFLOW_DATABASE_URL` | langflow | - | Postgres over the private network (auto-configured) |
| `LANGFLOW_ACCESS_SECURE` | langflow | true | Send login cookies only over HTTPS |
| `LANGFLOW_ENABLE_SIGNUP` | langflow | false | Public sign-up. Off: the admin adds users through the API (see the README) |
| `LANGFLOW_REFRESH_SECURE` | langflow | true | Send login cookies only over HTTPS |
| `LANGFLOW_NEW_USER_IS_ACTIVE` | langflow | false | New accounts stay inactive until the admin activates them |
| `LANGFLOW_SUPERUSER_PASSWORD` | langflow | (secret) | Admin password (generated). Read it here after deploy |
| `LANGFLOW_CUSTOM_COMPONENT_ADMIN_ONLY` | langflow | true | Only admins can create or edit custom components, which run Python on the server. Set to false to let every user write them |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/langflow`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-4)
