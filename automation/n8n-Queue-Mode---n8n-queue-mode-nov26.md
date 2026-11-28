# Deploy n8n Queue Mode on Railway

Self-hosted n8n workflow automation — queue mode, workers & Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-queue-mode-nov26)

## About

n8n is an open-source workflow automation tool for connecting APIs, databases and AI models without writing glue code. It ships a visual editor, hundreds of integrations, a REST API and a Code node for custom JavaScript or Python, a self-hosted alternative to Zapier, Make and Workato, with your credentials and execution history staying in your own database.

Most n8n templates run a single container on SQLite. That is fine for a demo and fragile for anything real: one process serves the editor, receives webhooks and runs every execution, so a long job blocks the rest and the database lives on a disk you cannot query. This template runs n8n in queue mode instead. The main instance serves the editor and receives webhooks, a separate worker pulls executions off a Redis queue, and PostgreSQL holds workflows, credentials and execution history. Both n8n processes share one encryption key, which is what lets the worker decrypt stored credentials. Scaling means raising the worker's replica count rather than rebuilding anything, and execution data is pruned after 14 days so the database does not grow unbounded.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| n8n | `n8nio/n8n:2.46.3` | Web service |
| n8n-worker | `n8nio/n8n:2.46.3` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private hostname of the Redis service, resolvable only from inside this project. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on over the private network. |
| `REDISUSER` | Redis | default | Redis username. 'default' is the standard user on Redis 6 and later. |
| `REDIS_URL` | Redis | - | Full Redis connection string, assembled from the host, port and password. |
| `REDISPASSWORD` | Redis | (secret) | Password the n8n services use to authenticate to Redis. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated automatically on deploy. Leave as is. |
| `DB_TYPE` | n8n | postgresdb | Database backend n8n uses. Must stay postgresdb for queue mode. |
| `N8N_HOST` | n8n | - | Public hostname Railway generates for this service. |
| `N8N_PORT` | n8n | 5678 | Port n8n listens on inside the container. |
| `WEBHOOK_URL` | n8n | - | Base URL used in webhook addresses. Kept for n8n versions before 2.30. |
| `N8N_PROTOCOL` | n8n | https | Protocol n8n builds its URLs with. Railway terminates TLS, so this is https. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n, so it reads the real client IP. |
| `EXECUTIONS_MODE` | n8n | queue | Set to queue so executions are handed to the worker via Redis. |
| `N8N_WEBHOOK_URL` | n8n | - | Public base URL n8n uses when generating webhook addresses. |
| `GENERIC_TIMEZONE` | n8n | UTC | Timezone used for schedule triggers and cron expressions. |
| `DB_POSTGRESDB_HOST` | n8n | - | Postgres hostname, injected from the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | - | Postgres port, injected from the Postgres service. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres database name, injected from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Generated on deploy and shared with the worker. Keep it if you ever migrate. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public URL of the editor, used in emails and OAuth redirects. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Deletes old execution records so the database does not grow without bound. |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | Redis hostname, injected from the Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n | - | Redis port, injected from the Redis service. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database name, injected from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password, injected from the Postgres service. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | How many hours of execution history to keep. 336 is 14 days. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | Redis password, injected from the Redis service. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n | default | Keeps binary data in Postgres so the worker and main instance share it without S3. |
| `DB_TYPE` | n8n-worker | postgresdb | Database backend n8n uses. Must stay postgresdb for queue mode. |
| `EXECUTIONS_MODE` | n8n-worker | queue | Set to queue so this service runs as a worker pulling jobs from Redis. |
| `GENERIC_TIMEZONE` | n8n-worker | UTC | Timezone used for schedule triggers and cron expressions. |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | Postgres hostname, injected from the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n-worker | - | Postgres port, injected from the Postgres service. |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | Postgres role, injected from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Shared with the main n8n service so this worker can decrypt stored credentials. |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | Redis hostname, injected from the Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | - | Redis port, injected from the Redis service. |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - | Postgres database name, injected from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | Postgres password, injected from the Postgres service. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | Redis password, injected from the Redis service. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n-worker | default | Keeps binary data in Postgres so the worker and main instance share it without S3. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `DATABASE_URL` | Postgres | - | Full Postgres connection string, assembled from the host, user, password and database. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres password, generated automatically on deploy. Leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser role created on first boot. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Start command:** `n8n worker --concurrency=5`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-queue-mode-nov26)
