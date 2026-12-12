# Deploy Flowise (Postgres, Persistent) on Railway

Flowise 3 AI agent builder with Postgres, volume and health check

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowise-postgres-persistent)

## About

Flowise is an open-source, drag-and-drop builder for AI agents and LLM apps: chatbots, RAG over your documents, multi-agent workflows and tool-using assistants, with OpenAI, Anthropic, Google, Ollama and many other models. This template deploys Flowise 3 with a PostgreSQL database and a volume, so your flows, credentials and uploads are never lost on a redeploy.

This template runs the official Flowise 3.1.4 image with Railway's PostgreSQL. Chatflows, agents, users, API keys and chat history are stored in Postgres, and uploaded files and logs on a volume. The keys that encrypt your saved credentials and sign logins are generated once at deploy time and stored as variables, so credentials keep working and nobody gets logged out when Flowise restarts. A health check (`/api/v1/ping`) makes sure each deploy is up before it goes live.

After deploying:

1. Open the public URL of the Flowise service **right away**. The first person to open it creates the administrator account.
2. Enter your name, email and a password to create that account.
3. Add your model provider keys under **Credentials**, then build your first chatflow or agentflow.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Flowise | `flowiseai/flowise:3.1.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Flowise | 3000 | Port Flowise listens on. Leave as is. |
| `APP_URL` | Flowise | - | Public URL of Flowise, used in links and emails. |
| `LOG_PATH` | Flowise | /data/logs | Folder on the volume for log files. |
| `DATABASE_HOST` | Flowise | - | Postgres host, taken from the Postgres service. |
| `DATABASE_NAME` | Flowise | - | Postgres database, taken from the Postgres service. |
| `DATABASE_PATH` | Flowise | /data | Folder on the volume for Flowise's local files. Leave as is. |
| `DATABASE_PORT` | Flowise | - | Postgres port, taken from the Postgres service. |
| `DATABASE_TYPE` | Flowise | postgres | Database engine. Leave as postgres. |
| `DATABASE_USER` | Flowise | (secret) | Postgres user, taken from the Postgres service. |
| `SECRETKEY_PATH` | Flowise | (secret) | Folder on the volume for Flowise's key files. Leave as is. |
| `SECURE_COOKIES` | Flowise | true | Send login cookies over HTTPS only. |
| `BLOB_STORAGE_PATH` | Flowise | /data/storage | Folder on the volume for uploaded files. |
| `DATABASE_PASSWORD` | Flowise | (secret) | Postgres password, taken from the Postgres service. |
| `NUMBER_OF_PROXIES` | Flowise | 1 | Proxies in front of Flowise (Railway's), so rate limits see real client IPs. |
| `TOKEN_HASH_SECRET` | Flowise | (secret) | Hashes invite and password-reset tokens. |
| `JWT_AUTH_TOKEN_SECRET` | Flowise | (secret) | Signs login tokens. Changing it logs everyone out. |
| `EXPRESS_SESSION_SECRET` | Flowise | (secret) | Signs session cookies. Changing it logs everyone out. |
| `JWT_REFRESH_TOKEN_SECRET` | Flowise | (secret) | Signs refresh tokens. Changing it logs everyone out. |
| `FLOWISE_SECRETKEY_OVERWRITE` | Flowise | (secret) | Key that encrypts your saved credentials (API keys). Don't change it, or saved credentials can't be read. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/flowise-postgres-persistent)
