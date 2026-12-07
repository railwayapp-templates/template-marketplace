# Deploy [UPDATED] n8n v3 Queue Mode (1-Click Production + AI Agents, MCP & Workers) on Railway

Self-host n8n in 1 click. Built for AI Agents, MCP tools & heavy workflows.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/updated-n8n-v3-que-1)

## About

Launch your own private, high-speed **n8n v3** workflow automation studio and AI Agent platform in under two minutes—with **no coding, no server setup, and no expensive monthly task limits**. Built with dedicated background **Workers** and isolated **Code Runners**, this edition handles heavy automations, webhooks, and AI Agents effortlessly without ever slowing down your dashboard.

Save hundreds of dollars every month compared to Zapier, Make.com, and n8n Cloud while keeping 100% ownership of your automations and business data.

---

Most automation platforms punish you for growing, charging steep monthly fees as soon as you add more steps, AI agents, or workflows. Meanwhile, basic single-server setups can slow down or freeze when you run multiple heavy automations at once.

Hosting this **n8n 3.x Production** setup on Railway solves both problems. It gives you the exact same drag-and-drop visual workflow builder and AI assistant tools on a high-speed, multi-worker cloud workspace. Everything is pre-connected and ready to use the moment you click deploy, so you can focus on growing your business instead of managing technology.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2-alpine` | Database |
| Runner | `n8nio/runners:3.4.4` | Worker |
| Worker | `n8nio/n8n:3.4.4` | Worker |
| Postgres | `pgvector/pgvector:pg17` | Database |
| Primary | `n8nio/n8n:3.4.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `N8N_RUNNERS_AUTH_TOKEN` | Runner | (secret) | Shared 32-character secret token referenced from N8N Primary to authenticate this runner with the Primary task broker. |
| `N8N_RUNNERS_TASK_BROKER_URI` | Runner | - | Shared 32-character secret token pulled from Primary to authenticate this Task Runner with the broker |
| `DB_TYPE` | Worker | postgresdb | Private internal hostname of the PostgreSQL database service |
| `EXECUTIONS_MODE` | Worker | queue | Private internal hostname of the Redis queue service |
| `N8N_RUNNERS_MODE` | Worker | external | Network interface (0.0.0.0) on which the Worker's task broker listens for private Runner connections |
| `DB_POSTGRESDB_HOST` | Worker | - | Port number used to connect to the PostgreSQL database |
| `DB_POSTGRESDB_PORT` | Worker | 5432 | Name of the PostgreSQL database shared with Primary |
| `DB_POSTGRESDB_USER` | Worker | (secret) | Password for authenticating with the PostgreSQL database |
| `N8N_ENCRYPTION_KEY` | Worker | - | Reads and writes binary workflow files via PostgreSQL (database) across isolated containers |
| `N8N_RUNNERS_ENABLED` | Worker | true | Runs task runners in external mode inside a separate dedicated container |
| `QUEUE_BULL_REDIS_HOST` | Worker | - | Port number used to connect to the Redis service |
| `QUEUE_BULL_REDIS_PORT` | Worker | 6379 | Password used to authenticate with the Redis service |
| `DB_POSTGRESDB_DATABASE` | Worker | - | Username for authenticating with the PostgreSQL database |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | --- Queue Mode & Redis --- |
| `N8N_RUNNERS_AUTH_TOKEN` | Worker | (secret) | Auto-generated 32-character secret token used to authenticate external Task Runners connecting to this Worker. |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | Enables the /healthz endpoint so Railway can monitor Worker health |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true | Seconds (30) the Worker waits for active workflows to finish before shutting down during redeploys |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Worker | database | Enforces strict file permissions (0600) on local n8n settings files |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Worker | 30 | --- Security, Storage & Packages --- |
| `N8N_COMMUNITY_PACKAGES_ENABLED` | Worker | true | Enables support for installing and running community-built n8n nodes. |
| `N8N_REINSTALL_MISSING_PACKAGES` | Worker | true | Automatically reinstalls missing community packages on startup so Workers stay in sync with nodes installed via Primary. |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | Worker | true | Allows AI Agent nodes to invoke community nodes as tools |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | Worker | 0.0.0.0 | Auto-generated 32-character secret token used to authenticate external Task Runners connecting to this Worker |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Worker | true | Allows the Worker to execute workflows containing community-built nodes |
| `N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE` | Worker | true | Automatically reinstalls community packages recorded in Postgres when a container boots (syncs Worker with Primary) |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Primary | 5678 | Public hostname assigned to the Primary n8n instance |
| `DB_TYPE` | Primary | postgresdb | Private internal hostname of the PostgreSQL database service |
| `N8N_HOST` | Primary | - | Protocol (https) used to construct external links and OAuth callbacks |
| `WEBHOOK_URL` | Primary | - | Number of reverse proxies in front of n8n (set to 1 for Railway's edge proxy) |
| `N8N_PROTOCOL` | Primary | https | Full base HTTPS URL used by the n8n editor UI and OAuth redirect URIs |
| `N8N_PROXY_HOPS` | Primary | 1 | --- Database (PostgreSQL) --- |
| `EXECUTIONS_MODE` | Primary | queue | Routes manual test executions from the UI through Redis to Workers for parity with production runs |
| `DB_POSTGRESDB_HOST` | Primary | - | Port number used to connect to the PostgreSQL database |
| `DB_POSTGRESDB_PORT` | Primary | 5432 | Name of the PostgreSQL database storing workflows, credentials, and execution data |
| `DB_POSTGRESDB_USER` | Primary | (secret) | Password for authenticating with the PostgreSQL database |
| `N8N_ENCRYPTION_KEY` | Primary | - | Stores binary payloads in PostgreSQL (database) so Primary and Workers share files seamlessly without shared disk volumes |
| `N8N_EDITOR_BASE_URL` | Primary | - | Public base URL used by external services to deliver incoming webhooks |
| `EXECUTIONS_DATA_PRUNE` | Primary | true | Maximum age in hours (168 = 7 days) before finished execution records are pruned |
| `QUEUE_BULL_REDIS_HOST` | Primary | - | Port number used to connect to the Redis service |
| `QUEUE_BULL_REDIS_PORT` | Primary | 6379 | Password used to authenticate with the Redis service |
| `DB_POSTGRESDB_DATABASE` | Primary | - | Username for authenticating with the PostgreSQL database |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) | --- Queue Mode & Redis --- |
| `EXECUTIONS_DATA_MAX_AGE` | Primary | 168 | Maximum number of execution records retained in PostgreSQL before older entries are pruned |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) | Enables queue health check reporting on the /healthz endpoint |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Primary | true | --- Security, Storage & Packages --- |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Primary | database | Enforces strict file permissions (0600) on the n8n configuration file |
| `N8N_COMMUNITY_PACKAGES_ENABLED` | Primary | true | Enables support for installing and running community-built n8n nodes. |
| `N8N_REINSTALL_MISSING_PACKAGES` | Primary | true | Enables community nodes in the UI anAutomatically reinstalls missing community packages on startup so Workers stay in sync with nodes installed via Primary.d execution engine |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | Primary | 10000 | Maximum number of execution records retained in PostgreSQL before older entries are pruned. |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | Primary | true | Allows AI Agent nodes to invoke community nodes as tools |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Primary | true | Private internal hostname of the Redis queue service |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Primary | true | Allows installation and execution of community-built n8n nodes |
| `N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE` | Primary | true | Automatically reinstalls community packages recorded in Postgres when a container boots (syncs Worker with Primary) |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Volume:** `/home/node/.n8n`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/updated-n8n-v3-que-1)
