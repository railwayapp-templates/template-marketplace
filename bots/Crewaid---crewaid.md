# Deploy Crewaid on Railway

A crew of AI teammates for founders and small teams.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crewaid)

## About

Crewaid is an open-source platform for self-hosting AI teammates. Each bot has its own Linux desktop and can browse, use skills, and collaborate with other bots. Use Crewaid Lite to assign work and watch your bots’ desktops live.

This template deploys the Crewaid Orchestrator, Postgres, and Redis. Railway configures private database connections, generates authentication and encryption secrets, and mounts a volume for attachments and deliverables. The Orchestrator applies database migrations at startup.

1. Create a scoped [Instabox](https://instabox.sh) API key with machines:read, machines:write, and machines:delete permissions. Enter it as INSTABOX_API_KEY when you deploy.
2. When the Crewaid service is healthy, copy its public HTTPS URL from Railway.
3. Install Crewaid Lite for [macOS](https://downloads.crewaid.io/desktop/selfhosted/mac) or [Windows](https://downloads.crewaid.io/desktop/selfhosted/windows). Paste the URL, create an account, and connect a model provider in the app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| crewaid | [Natanael-Exe/crewaid](https://github.com/Natanael-Exe/crewaid) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | crewaid | 3000 | Orchestrator HTTP port for Railway routing and health checks. |
| `REDIS_URL` | crewaid | - | Private Redis connection for queues and routines. |
| `ARTIFACT_DIR` | crewaid | /var/lib/crewaid/artifacts | Mounted volume for attachments and deliverables. |
| `DATABASE_URL` | crewaid | - | Private PostgreSQL connection for Crewaid data. |
| `CREDENTIAL_KEY` | crewaid | (secret) | Encrypts MCP OAuth tokens. Store this key separately from database backups. |
| `BETTER_AUTH_URL` | crewaid | - | Public HTTPS origin of your orchestrator |
| `CREWAID_EDITION` | crewaid | selfhosted | Enables email and password accounts for your self-hosted server. |
| `CREWAID_VERSION` | crewaid | auto | Reports the matching Crewaid Lite version in the server health response. |
| `INSTABOX_API_KEY` | crewaid | (secret) | From instabox.sh, Scoped API key (machines:read, machines:write, machines:delete) |
| `SANDBOX_PROVIDER` | crewaid | instabox | Delegates bot Linux desktops to Instabox |
| `BETTER_AUTH_SECRET` | crewaid | (secret) | Signs authentication sessions. Railway generates a unique secret for each deployment of the template. |
| `SANDBOX_MAX_RUNNING` | crewaid | 1 | Matches Instabox Free plan's 1-computer limit; raise on paid plans |
| `SANDBOX_INSTABOX_IMAGE` | crewaid | ghcr.io/natanael-exe/crewaid-sandbox:latest | Public desktop image pulled automatically inside each VM (optional; default) |
| `CREWAID_CREDENTIAL_KEYRING` | crewaid | (secret) | Encrypts provider credentials and chat messages. Store this key separately from database backups. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/crewaid/artifacts`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Bots · **Languages:** TypeScript, Python, JavaScript, CSS, Shell, Dockerfile, PLpgSQL, HTML

[View on Railway →](https://railway.com/deploy/crewaid)
