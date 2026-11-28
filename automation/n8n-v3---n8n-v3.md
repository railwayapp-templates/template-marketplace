# Deploy n8n v3 on Railway

A scalable n8n 3.0 setup with dedicated workers, runners, and webhooks.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-v3)

## About

n8n v3 is the next generation of n8n workflow automation, with improvements focused on reliability, stability, and security.

This Railway template deploys n8n v3 using a distributed architecture with a dedicated Main instance, Webhook Processor, Worker, external Task Runner, PostgreSQL, and Redis.

It provides queue-based workflow execution, isolated code execution, and dedicated webhook handling without the overhead of multiple Workers and Runners.

**⚠️ Preview Release:** This template currently uses n8n v3 nightly images. These are development builds intended for testing and evaluation, not stable production use. Upgrade to matching stable images when n8n v3 becomes generally available.

Hosting n8n v3 on Railway enables a modular workflow automation environment with separate services for management, webhook handling, workflow execution, and code execution.

The Main instance provides the Editor UI, REST API, workflow scheduling, and orchestration. A dedicated Webhook Processor handles production webhook traffic, while Redis distributes workflow executions to a dedicated Worker.

The Worker runs workflows independently and communicates with an external Task Runner to execute JavaScript and Python Code nodes in an isolated environment.

PostgreSQL stores persistent application data, while Railway Private Networking keeps internal services connected without exposing them publicly.

This architecture provides a scalable foundation for automation workloads while keeping infrastructure complexity and resource usage manageable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Webhook Processor | `n8nio/n8n:v3-nightly` | Web service |
| Worker | `n8nio/n8n:v3-nightly` | Worker |
| Redis | `redis:8.2.1` | Database |
| Task Runner | `n8nio/n8n:v3-nightly` | Worker |
| Main | `n8nio/n8n:v3-nightly` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Webhook Processor | UTC | Container timezone |
| `DB_TYPE` | Webhook Processor | postgresdb | Use PostgreSQL as the shared n8n database |
| `N8N_PORT` | Webhook Processor | 5678 | HTTP port for production webhook requests |
| `N8N_PROXY_HOPS` | Webhook Processor | 1 | Trust one Railway reverse proxy |
| `EXECUTIONS_MODE` | Webhook Processor | queue | Queue webhook-triggered executions through Redis |
| `N8N_WEBHOOK_URL` | Webhook Processor | - | Public production webhook base URL |
| `GENERIC_TIMEZONE` | Webhook Processor | UTC | Default workflow timezone |
| `N8N_RUNNERS_MODE` | Webhook Processor | external | Disable deprecated internal task runner mode |
| `DB_POSTGRESDB_HOST` | Webhook Processor | - | PostgreSQL private host from Railway |
| `DB_POSTGRESDB_PORT` | Webhook Processor | - | PostgreSQL connection port |
| `DB_POSTGRESDB_USER` | Webhook Processor | (secret) | PostgreSQL database username |
| `N8N_ENCRYPTION_KEY` | Webhook Processor | - | Reuse the Main encryption key |
| `N8N_LISTEN_ADDRESS` | Webhook Processor | :: | Listen on IPv6 interfaces for Railway networking |
| `QUEUE_BULL_REDIS_HOST` | Webhook Processor | - | Redis private host from Railway |
| `QUEUE_BULL_REDIS_PORT` | Webhook Processor | - | Redis connection port |
| `DB_POSTGRESDB_DATABASE` | Webhook Processor | - | Shared n8n database name |
| `DB_POSTGRESDB_PASSWORD` | Webhook Processor | (secret) | PostgreSQL database password |
| `N8N_DIAGNOSTICS_ENABLED` | Webhook Processor | false | Disable anonymous diagnostic telemetry |
| `QUEUE_BULL_REDIS_PASSWORD` | Webhook Processor | (secret) | Redis authentication password |
| `QUEUE_BULL_REDIS_USERNAME` | Webhook Processor | (secret) | Redis authentication username |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Webhook Processor | database | Use database-backed binary data storage for queue compatibility |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Webhook Processor | true | Enforce secure permissions on n8n settings files |
| `TZ` | Worker | UTC | Container timezone |
| `DB_TYPE` | Worker | postgresdb | Use PostgreSQL as the shared n8n database |
| `EXECUTIONS_MODE` | Worker | queue | Process workflows from the Redis queue |
| `GENERIC_TIMEZONE` | Worker | UTC | Default workflow timezone |
| `N8N_RUNNERS_MODE` | Worker | external | Use the dedicated external Task Runner |
| `DB_POSTGRESDB_HOST` | Worker | - | PostgreSQL private host |
| `DB_POSTGRESDB_PORT` | Worker | - | PostgreSQL port |
| `DB_POSTGRESDB_USER` | Worker | (secret) | PostgreSQL username |
| `N8N_ENCRYPTION_KEY` | Worker | - | Reuse the Main encryption key for credentials |
| `QUEUE_BULL_REDIS_HOST` | Worker | - | Redis private host |
| `QUEUE_BULL_REDIS_PORT` | Worker | - | Redis connection port |
| `DB_POSTGRESDB_DATABASE` | Worker | - | Shared n8n database name |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | PostgreSQL password |
| `N8N_RUNNERS_AUTH_TOKEN` | Worker | (secret) | Generate a shared Worker-to-Runner authentication token |
| `N8N_RUNNERS_BROKER_PORT` | Worker | 5679 | Private task broker port |
| `N8N_NATIVE_PYTHON_RUNNER` | Worker | true | Enable native Python execution in Code nodes |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | Redis authentication password |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | Redis authentication username |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true | Enable Worker health and readiness endpoints |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Worker | 60 | Allow in-progress jobs time to finish during shutdown |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | Worker | :: | Listen on IPv6 and compatible network interfaces |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Worker | true | Enforce secure settings file permissions |
| `REDISHOST` | Redis | - | Redis hostname on Railway private networking |
| `REDISPORT` | Redis | 6379 | Default Redis TCP port |
| `REDISUSER` | Redis | default | Default Redis ACL username |
| `REDIS_URL` | Redis | - | Full Redis connection string using Railway private networking |
| `REDISPASSWORD` | Redis | (secret) | Compatibility alias exposing the Redis password under the REDISPASSWORD variable |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated 32-character Redis password using alphabetic characters |
| `TZ` | Task Runner | UTC | Set the container timezone to UTC |
| `GENERIC_TIMEZONE` | Task Runner | UTC | Match the default timezone of the n8n instances |
| `N8N_RUNNERS_AUTH_TOKEN` | Task Runner | (secret) | Authenticate using the shared Worker task broker token |
| `N8N_RUNNERS_MAX_PAYLOAD` | Task Runner | 1073741824 | Maximum task payload size of 1 GiB |
| `N8N_RUNNERS_MAX_CONCURRENCY` | Task Runner | 5 | Allow up to five concurrent Code node tasks per runner |
| `N8N_RUNNERS_TASK_BROKER_URI` | Task Runner | - | Connect to the Worker task broker through Railway private networking |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | Task Runner | 15 | Shut down idle runner processes after 15 seconds |
| `N8N_RUNNERS_LAUNCHER_HEALTH_CHECK_PORT` | Task Runner | 5680 | Internal health-check server port |
| `TZ` | Main | UTC | Container operating system timezone |
| `DB_TYPE` | Main | postgresdb | Use PostgreSQL as the primary n8n database |
| `N8N_PORT` | Main | 5678 | Port for n8n Editor and REST API |
| `N8N_PROXY_HOPS` | Main | 1 | Trust the Railway reverse proxy |
| `EXECUTIONS_MODE` | Main | queue | Use Redis-backed workflow execution queue |
| `N8N_WEBHOOK_URL` | Main | - | Public base URL for production webhooks |
| `GENERIC_TIMEZONE` | Main | UTC | Default timezone used by n8n workflows |
| `N8N_RUNNERS_MODE` | Main | external | Disable deprecated internal task runner mode |
| `DB_POSTGRESDB_HOST` | Main | - | PostgreSQL private host from Railway |
| `DB_POSTGRESDB_PORT` | Main | - | PostgreSQL connection port |
| `DB_POSTGRESDB_USER` | Main | (secret) | PostgreSQL database username |
| `N8N_ENCRYPTION_KEY` | Main | - | Generate one shared encryption key for Main, Worker, and Webhook |
| `N8N_LISTEN_ADDRESS` | Main | :: | Listen on IPv6 interfaces for Railway networking |
| `N8N_EDITOR_BASE_URL` | Main | - | Public URL of the n8n Editor |
| `EXECUTIONS_DATA_PRUNE` | Main | true | Enable automatic cleanup of saved executions |
| `QUEUE_BULL_REDIS_HOST` | Main | - | Redis private host from Railway |
| `QUEUE_BULL_REDIS_PORT` | Main | - | Redis connection port |
| `DB_POSTGRESDB_DATABASE` | Main | - | PostgreSQL database name |
| `DB_POSTGRESDB_PASSWORD` | Main | (secret) | PostgreSQL database password |
| `EXECUTIONS_DATA_MAX_AGE` | Main | 168 | Retain execution data for up to seven days |
| `N8N_DIAGNOSTICS_ENABLED` | Main | false | Disable anonymous diagnostic telemetry |
| `QUEUE_BULL_REDIS_PASSWORD` | Main | (secret) | Redis authentication password |
| `QUEUE_BULL_REDIS_USERNAME` | Main | (secret) | Redis authentication username |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Main | database | Store persistent binary data in PostgreSQL for queue compatibility |
| `N8N_DISABLE_PRODUCTION_MAIN_PROCESS` | Main | true | Disable production webhook handling on Main |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Main | true | Enforce secure n8n settings file permissions |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `n8n webhook`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `n8n worker --concurrency=10`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `n8n start`
- **Volume:** `/home/node/.n8n`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-v3)
