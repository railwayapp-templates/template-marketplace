# Deploy n8n Queue Mode with Task Runners on Railway

n8n queue mode with a worker, external task runners and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-queue-mode-with-task-runners)

## About

n8n is an open-source workflow automation platform. This template runs it in queue mode: the main instance serves the editor and webhooks, a separate worker executes workflows, and a dedicated task runner executes Code node JavaScript and Python in isolation. Postgres with pgvector and Redis are included.

The stack has five services on Railway's private network. The n8n service handles the editor, API and webhooks and pushes executions to Redis. The Worker pulls jobs from Redis and runs them with a concurrency of 10. The Runner connects to the Worker's task broker and runs Code node tasks outside the n8n process, which is the setup n8n recommends for production. Postgres stores workflows, credentials and execution data on a volume, and its pgvector extension is available for AI agent memory and vector store nodes. Redis keeps the queue on its own volume. The encryption key, runner token and database password are generated at deploy time. Manual test runs are also sent to the Worker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:2.45.4` | Web service |
| Runner | `n8nio/runners:2.45.4` | Worker |
| Postgres | `pgvector/pgvector:1.0.0-pg18` | Database |
| Redis | `redis:8.2` | Database |
| Worker | `n8nio/n8n:2.45.4` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | n8n | 5678 | Port Railway routes public traffic and healthchecks to. |
| `DB_TYPE` | n8n | postgresdb | Database type. Queue mode requires postgresdb. |
| `N8N_HOST` | n8n | - | Public hostname of the n8n editor. |
| `N8N_PORT` | n8n | 5678 | Port n8n listens on. |
| `WEBHOOK_URL` | n8n | - | Public base URL for webhooks on n8n versions before 2.30. |
| `N8N_PROTOCOL` | n8n | https | Protocol used in generated URLs. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of reverse proxies in front of n8n. Railway adds one. |
| `EXECUTIONS_MODE` | n8n | queue | Set to queue so executions are sent to the Worker through Redis. |
| `N8N_WEBHOOK_URL` | n8n | - | Public base URL for webhooks. |
| `GENERIC_TIMEZONE` | n8n | UTC | Timezone used by the instance, for example UTC or Europe/Berlin. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private hostname of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Postgres port. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user, referenced from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Generated key that encrypts stored credentials. Do not change after first deploy. |
| `N8N_LISTEN_ADDRESS` | n8n | :: | Listen on IPv4 and IPv6 for Railway networking. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public URL of the n8n editor. |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | Private hostname of the Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n | 6379 | Redis port. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database name, referenced from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password, referenced from the Postgres service. |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n | (secret) | Generated secret shared by the Worker and Runner services. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | Redis password, referenced from the Redis service. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n | (secret) | Redis user, referenced from the Redis service. |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n | true | Lets the Redis client resolve IPv4 and IPv6 private addresses. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n | true | Sends manual test runs to the Worker so Code nodes use the Runner. |
| `GENERIC_TIMEZONE` | Runner | UTC | Timezone used by the instance, for example UTC or Europe/Berlin. |
| `N8N_RUNNERS_AUTH_TOKEN` | Runner | (secret) | Shared secret the runner uses to authenticate with the worker task broker. |
| `N8N_RUNNERS_TASK_BROKER_URI` | Runner | - | Private URL of the worker task broker that this runner connects to. |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | Runner | 15 | Seconds of inactivity before an idle runner process shuts down. |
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
| `PORT` | Worker | 5678 | Port Railway uses for the worker healthcheck. |
| `DB_TYPE` | Worker | postgresdb | Database type. Queue mode requires postgresdb. |
| `N8N_PORT` | Worker | 5678 | Port the worker health server listens on. |
| `EXECUTIONS_MODE` | Worker | queue | Set to queue so this instance pulls executions from Redis. |
| `GENERIC_TIMEZONE` | Worker | UTC | Timezone used by the instance, for example UTC or Europe/Berlin. |
| `N8N_RUNNERS_MODE` | Worker | external | Runs Code node tasks in the separate Runner service. |
| `DB_POSTGRESDB_HOST` | Worker | - | Private hostname of the Postgres service. |
| `DB_POSTGRESDB_PORT` | Worker | 5432 | Postgres port. |
| `DB_POSTGRESDB_USER` | Worker | (secret) | Postgres user, referenced from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | Worker | - | Credential encryption key. Must match the n8n service. |
| `N8N_LISTEN_ADDRESS` | Worker | :: | Listen on IPv4 and IPv6 for Railway private networking. |
| `QUEUE_BULL_REDIS_HOST` | Worker | - | Private hostname of the Redis service. |
| `QUEUE_BULL_REDIS_PORT` | Worker | 6379 | Redis port. |
| `DB_POSTGRESDB_DATABASE` | Worker | - | Postgres database name, referenced from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | Postgres password, referenced from the Postgres service. |
| `N8N_RUNNERS_AUTH_TOKEN` | Worker | (secret) | Shared secret the Runner service uses to reach the task broker. |
| `N8N_NATIVE_PYTHON_RUNNER` | Worker | true | Enables the native Python runner for Code nodes. |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | Redis password, referenced from the Redis service. |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | Redis user, referenced from the Redis service. |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true | Enables the worker health endpoints used by the healthcheck. |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true | Lets the Redis client resolve IPv4 and IPv6 private addresses. |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | Worker | :: | Lets the Runner service reach the task broker over the private network. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `n8n worker --concurrency=10`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-queue-mode-with-task-runners)
