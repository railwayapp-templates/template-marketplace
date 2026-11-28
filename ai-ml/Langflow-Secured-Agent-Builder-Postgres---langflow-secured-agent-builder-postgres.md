# Deploy Langflow Secured Agent Builder + Postgres on Railway

Langflow agent builder with login enforced, signup off and Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-secured-agent-builder-postgres)

## About

Langflow is an open source visual builder for AI agents and workflows. You drag components (LLMs, prompts, vector stores, tools, MCP servers) onto a canvas, test them in the playground, and serve each flow as an API or an MCP server.

Hosting Langflow means running the Langflow server next to a PostgreSQL database that stores your flows, users and global variables, plus a persistent folder for uploaded files and knowledge bases. This template runs the official `langflowai/langflow:1.13.1` image (pinned) with a volume at `/app/langflow` and a private PostgreSQL 17 service.

The instance is locked down from the first boot. Since version 1.13 Langflow requires sign in and will not start without an admin password, which is why many older templates now crash. Here the admin password and the encryption key are generated for you, automatic login is off, and public sign up is disabled, so nobody else can claim your instance.

**Plan requirement:** Langflow needs at least 2 GB of RAM. Deploy on the Railway Hobby plan or higher. The Free plan (0.5 GB per service) and the Trial (1 GB) run out of memory.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Langflow | `langflowai/langflow:1.13.1` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Langflow | 7860 | Port Railway's healthcheck and edge proxy probe. Keep it equal to LANGFLOW_PORT. |
| `DB_WAIT_HOST` | Langflow | - | Host the start command waits for (port 5432) before launching Langflow, because the Postgres version preflight does not retry. |
| `LANGFLOW_HOST` | Langflow | 0.0.0.0 | Bind address. gunicorn binds host:port, so a bare :: would break the bind string; 0.0.0.0 is what Railway's IPv4 healthcheck reaches. |
| `LANGFLOW_PORT` | Langflow | 7860 | Port Langflow (gunicorn) listens on. Keep it equal to PORT. |
| `OPENAI_API_KEY` | Langflow | (secret) | Optional. Imported as a global variable for the admin; you can also add provider keys later in Settings. |
| `LANGFLOW_WORKERS` | Langflow | 1 | gunicorn worker count. Each worker loads every component (about 1 GB RAM), and local knowledge bases require a single worker. |
| `ANTHROPIC_API_KEY` | Langflow | (secret) | Optional. Imported as a global variable for the admin; you can also add provider keys later in Settings. |
| `LANGFLOW_LOG_LEVEL` | Langflow | info | Log level (upstream default is critical, which hides startup progress in Railway logs). |
| `LANGFLOW_SUPERUSER` | Langflow | admin | Admin username created on first boot. |
| `LANGFLOW_AUTO_LOGIN` | Langflow | (secret) | Keep false. true skips the login screen and gives every visitor the admin account. |
| `LANGFLOW_CONFIG_DIR` | Langflow | /app/langflow | Volume path for uploaded files, the secret_key file, logs and caches. Must match the volume mount. |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | Encrypts stored credentials and global variables and signs JWTs. Set once and never rotate, or saved API keys become unreadable. |
| `LANGFLOW_DATABASE_URL` | Langflow | - | Postgres connection string over the private network (Langflow requires PostgreSQL 15 or newer). Alembic migrations run on boot. |
| `LANGFLOW_DO_NOT_TRACK` | Langflow | - | Optional. Set to true to disable Langflow's anonymous usage telemetry. |
| `LANGFLOW_ENABLE_SIGNUP` | Langflow | false | Public self registration. Off so nobody can sign up on your instance; the admin can still add users from Settings. |
| `LANGFLOW_NEW_USER_IS_ACTIVE` | Langflow | false | New accounts stay inactive until the admin activates them. |
| `LANGFLOW_SUPERUSER_PASSWORD` | Langflow | (secret) | Generated admin password, required when AUTO_LOGIN is false. Only applied when the account is first created; changing it later does not reset the password. |
| `LANGFLOW_KNOWLEDGE_BASES_DIR` | Langflow | /app/langflow/knowledge_bases | Local knowledge base storage, kept on the volume (the upstream default ~/.langflow is not persisted). |
| `LANGFLOW_DATABASE_CONNECTION_RETRY` | Langflow | true | Retry the database connection on boot instead of crashing while Postgres is still starting. |
| `POSTGRES_DB` | Postgres | langflow | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |

## Configuration

- **Start command:** `sh -c 'i=0; while [ "$i" -lt 90 ]; do python -c "import socket,sys; socket.create_connection((sys.argv[1], 5432), 3)" "$DB_WAIT_HOST" 2>/dev/null && break; i=$((i+1)); echo "waiting for Postgres at $DB_WAIT_HOST:5432 ($i/90)"; sleep 2; done; exec langflow run'`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/langflow`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-secured-agent-builder-postgres)
