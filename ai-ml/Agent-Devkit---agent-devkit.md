# Deploy Agent Devkit on Railway

AI-powered QA and product delivery platform

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-devkit)

## About

Agent Devkit (ADK) is an open-source QA and product-delivery platform driven by AI assistants. It combines a knowledge base, specs, test plans, agents, design prototypes and Playwright E2E automation in shared workspaces, and exposes everything to Claude, Codex and other assistants through an MCP server.

Hosting Agent Devkit means running five connected services: a PostgreSQL database, the REST API, the React web app, a remote MCP server and a Playwright E2E worker. This template provisions all of them in one click, generates every secret (encryption key, worker token, OAuth secret) and wires the services together over Railway's private network. When the deploy finishes, you open the Web service, create your account and first workspace, and connect your AI assistant through the ADK CLI or the remote MCP endpoint. SMTP and Google/GitHub OAuth are optional and can be added later.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Backend | [lucaseduardocrp/agent-devkit](https://github.com/lucaseduardocrp/agent-devkit) | Web service |
| E2E Worker - Playwright  | [lucaseduardocrp/agent-devkit](https://github.com/lucaseduardocrp/agent-devkit) | Web service |
| ADK MCP | [lucaseduardocrp/agent-devkit](https://github.com/lucaseduardocrp/agent-devkit) | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| AI CLI Bridge | [lucaseduardocrp/agent-devkit](https://github.com/lucaseduardocrp/agent-devkit) | Worker |
| Frontend | [lucaseduardocrp/agent-devkit](https://github.com/lucaseduardocrp/agent-devkit) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | Backend | - | Runtime mode of the API. Keep as `production`. |
| `SMTP_URL` | Backend | - | Optional. SMTP connection URL (for example `smtp://user:pass@host:587`) used to send password-recovery emails. Leave empty to disable email. |
| `LOG_LEVEL` | Backend | - | Verbosity of API logs (`error`, `warn`, `info` or `debug`). Use `info` unless you are troubleshooting. |
| `SMTP_FROM` | Backend | - | Optional. Sender address shown on emails sent by ADK (for example `ADK <no-reply@example.com>`). Only used when `SMTP_URL` is set. |
| `E2E_R2_URL` | Backend | - | Optional. S3-compatible endpoint of your Cloudflare R2 bucket for E2E videos and screenshots. Leave empty to store artifacts in PostgreSQL. (verify) |
| `REDIS_URL ` | Backend | - | Cache database |
| `DATABASE_URL` | Backend | - | PostgreSQL connection string. Filled in automatically from the Postgres service over Railway's private network. |
| `E2E_WORKER_URL` | Backend | - | Internal URL of the E2E Worker service, used by the API to dispatch Playwright runs. Filled in automatically. |
| `E2E_WORKER_TOKEN` | Backend | (secret) | Shared secret between the API and the E2E Worker. Generated automatically; must match the worker's value. |
| `DATABASE_PROVIDER` | Backend | - | Database engine used by Prisma. Keep as `postgresql`. (verify) |
| `E2E_R2_ACCESS_KEY_ID` | Backend | - | Optional. Access key ID of your R2 API token. Only needed when using R2 storage. |
| `E2E_R2_SECRET_ACCESS_KEY` | Backend | (secret) | Optional. Secret access key of your R2 API token. Only needed when using R2 storage. |
| `INTEGRATION_ENCRYPTION_KEY` | Backend | - | Secret used to encrypt stored integration credentials (Azure DevOps, test-management tools). Generated automatically; do not change it after first use, or saved integrations become unreadable. |
| `E2E_R2_URL` | E2E Worker - Playwright  | - | Optional. S3-compatible endpoint of your Cloudflare R2 bucket. Must match the API's value. Leave empty to use PostgreSQL storage. (verify) |
| `DATABASE_URL` | E2E Worker - Playwright  | - | PostgreSQL connection string, shared with the API. Filled in automatically. |
| `E2E_WORKER_TOKEN` | E2E Worker - Playwright  | (secret) | Shared secret used to authenticate requests from the API. Filled in automatically; must match the API's value. |
| `E2E_R2_ACCESS_KEY_ID` | E2E Worker - Playwright  | - | Optional. R2 access key ID. Must match the API's value. |
| `E2E_WORKER_CONCURRENCY` | E2E Worker - Playwright  | - | Maximum number of Playwright runs executed at the same time. Start with `1` or `2`; raise it only if the service has enough CPU and memory. |
| `E2E_R2_SECRET_ACCESS_KEY` | E2E Worker - Playwright  | (secret) | Optional. R2 secret access key. Must match the API's value. |
| `INTEGRATION_ENCRYPTION_KEY` | E2E Worker - Playwright  | - | Must be identical to the API's key so the worker can decrypt integration credentials. Filled in automatically from the API service. |
| `ADK_API_URL` | ADK MCP | - | Internal URL of the ADK API that the MCP server talks to. Filled in automatically. |
| `ADK_MCP_PUBLIC_URL` | ADK MCP | - | Public URL of this MCP service (for example `https://your-mcp.up.railway.app`). Used for OAuth redirects when connecting claude.ai and other remote clients. Filled in automatically. |
| `ADK_MCP_OAUTH_SECRET` | ADK MCP | (secret) | Secret used to sign OAuth tokens issued by the MCP server. Generated automatically; keep it private. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | - | Name of the database created for ADK. Default is fine. |
| `DATABASE_URL` | Postgres | - | Full connection string assembled from the values above. Referenced by the API and the E2E Worker. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. Default is fine. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated automatically. |
| `TZ` | AI CLI Bridge | - | Process time zone, for example America/Sao_Paulo. It affects logs and scheduling. |
| `PORT` | AI CLI Bridge | - | HTTP port the service listens on. Railway injects this automatically, so you normally don't need to set it. |
| `ADK_MCP_URL` | AI CLI Bridge | - | URL of the ADK MCP server that the Bridge connects to or exposes. This is the public or internal address of the MCP service. |
| `BRIDGE_ADK_URL` | AI CLI Bridge | - | Base URL of the ADK API. The Bridge uses it to talk to the ADK backend (registration, queues, results). |
| `BRIDGE_WORKDIR` | AI CLI Bridge | - | Working directory where the Bridge runs tasks, for example where it clones repositories or runs commands. It can be ephemeral. |
| `BRIDGE_DATA_DIR` | AI CLI Bridge | - | Directory where the Bridge stores persistent data, such as state, queues and logs. On Railway, point it at a mounted Volume, otherwise the data is lost on every deploy. |
| `BRIDGE_HOMES_DIR` | AI CLI Bridge | - | Directory holding the isolated per-user or per-session "homes", such as AI CLI settings and logins. It also needs a persistent volume. |
| `BRIDGE_SHARED_TOKEN` | AI CLI Bridge | (secret) | Shared token that authenticates communication between the Bridge and ADK. The same value must be set on both sides. Treat it as a secret. |
| `BRIDGE_ENCRYPTION_KEY` | AI CLI Bridge | - | Secret key used to encrypt sensitive data at rest, such as user tokens and credentials. Generate a long random value, for example openssl rand -hex 32. If you change it, anything encrypted earlier can no longer be decrypted. |
| `VITE_API_BASE_URL` | Frontend | - | Public URL of the ADK API that the web app calls from the browser (for example https://your-api.up.railway.app). Filled in automatically from the API service domain. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, CSS, Shell, PowerShell, PLpgSQL, Dockerfile, HTML, Batchfile

[View on Railway →](https://railway.com/deploy/agent-devkit)
