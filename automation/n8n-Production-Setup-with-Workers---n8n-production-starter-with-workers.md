# Deploy n8n Production Setup with Workers on Railway

Production-ready latest n8n with workers, Redis & Postgres - Nov 2026

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-production-starter-with-workers)

## About

n8n Production Setup with Workers is a production deployment of n8n on Railway using queue mode: a main instance for the editor, API and webhooks, dedicated worker services that execute workflows, Redis for the queue, and PostgreSQL for workflows, credentials and execution history. It is built for automations that need to keep running when one of them is slow.

In queue mode, the work of running a workflow is separated from the instance you interact with.

The main service, named **n8n admin**, serves the editor UI, authentication, the REST API and webhook endpoints, and decides what needs to run. The **n8n worker** service pulls jobs from Redis and executes them, so a long-running workflow never blocks the editor or delays a webhook. **Redis** carries the queue, and **PostgreSQL** stores workflows, credentials and execution data.

Everything the deploy needs is generated for you: the Postgres and Redis passwords, and the n8n encryption key that protects stored credentials. The worker reads that same key from the main service, which is what lets it decrypt the credentials a workflow uses, and it is also the value to keep a copy of if you ever migrate the stack elsewhere.

Volumes are attached to Postgres, Redis and the main n8n instance, so workflows, queued jobs and local n8n state survive redeploys. Execution history is pruned automatically: the defaults keep 14 days or 10,000 executions, whichever comes first, which stops the database growing without limit on a busy instance.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n worker | `n8nio/n8n:2.48.4` | Worker |
| n8n admin | `n8nio/n8n:2.48.4` | Web service |
| redis for n8n | `redis:8.2.11` | Database |
| postgres for n8n | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | n8n worker | 5678 | Port the worker's health server listens on, and the port Railway probes. |
| `DB_TYPE` | n8n worker | postgresdb | Database backend. Must match the main instance. |
| `N8N_LOG_LEVEL` | n8n worker | info | Log verbosity: error, warn, info, debug. Use debug only while troubleshooting. |
| `EXECUTIONS_MODE` | n8n worker | queue | Pulls jobs from the Redis queue. Must match the main instance. |
| `N8N_USER_FOLDER` | n8n worker | /home/node/.n8n | Directory for n8n's settings and installed community nodes. |
| `N8N_WEBHOOK_URL` | n8n worker | - | Base URL a worker uses when a running workflow needs a public callback address, such as a Wait node resume link. |
| `DB_POSTGRESDB_HOST` | n8n worker | - | Postgres hostname, taken from the bundled Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n worker | - | Postgres port, taken from the bundled Postgres service. |
| `DB_POSTGRESDB_USER` | n8n worker | (secret) | Postgres username, taken from the bundled Postgres service. |
| `EXECUTIONS_TIMEOUT` | n8n worker | -1 | Default seconds before a workflow is stopped. -1 means no limit. |
| `N8N_ENCRYPTION_KEY` | n8n worker | - | Must match the main instance, or this worker cannot decrypt credentials. |
| `EXECUTIONS_DATA_PRUNE` | n8n worker | true | Deletes old execution data automatically. Must match the main instance. |
| `QUEUE_BULL_REDIS_HOST` | n8n worker | - | Redis hostname for the job queue, taken from the bundled Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n worker | - | Redis port for the job queue, taken from the bundled Redis service. |
| `DB_POSTGRESDB_DATABASE` | n8n worker | - | Postgres database name, taken from the bundled Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n worker | (secret) | Postgres password, taken from the bundled Postgres service. |
| `EXECUTIONS_TIMEOUT_MAX` | n8n worker | 3600 | Highest timeout a workflow may set for itself, in seconds. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n worker | 336 | Age in hours after which executions are pruned. 336 is 14 days. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n worker | (secret) | Redis password for the job queue, taken from the bundled Redis service. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n worker | (secret) | Redis username for the job queue, taken from the bundled Redis service. |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n worker | true | Serves the worker health endpoints. Off by default, so without it the healthcheck below has nothing to probe. |
| `EXECUTIONS_DATA_SAVE_ON_ERROR` | n8n worker | all | Whether to store execution data for failed runs: all or none. |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n worker | true | Reinstalls community nodes on startup. This service has no volume, so without it a workflow using a community node fails on the worker but works in the editor. |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n worker | 10000 | Maximum executions kept. Older ones are pruned once this is exceeded. |
| `EXECUTIONS_DATA_SAVE_ON_SUCCESS` | n8n worker | all | Whether to store execution data for successful runs: all or none. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | n8n worker | true | Removes the public DNS fallback that can win the race during private network startup on Alpine images, which otherwise breaks Postgres and Redis lookups. |
| `EXECUTIONS_DATA_SAVE_ON_PROGRESS` | n8n worker | false | Saves data after every node. Useful for debugging, costly in database writes. |
| `EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS` | n8n worker | true | Stores data for runs started manually from the editor. |
| `PORT` | n8n admin | 5678 | Port n8n listens on. Railway routes public traffic to it. |
| `DB_TYPE` | n8n admin | postgresdb | Database backend. Postgres is required for queue mode. |
| `N8N_METRICS` | n8n admin | true | Exposes Prometheus metrics at /metrics. |
| `N8N_LOG_LEVEL` | n8n admin | info | Log verbosity: error, warn, info, debug. Use debug only while troubleshooting. |
| `N8N_AI_ENABLED` | n8n admin | false | Enables n8n's built-in AI assistant features. Set true and add a provider key to use them. |
| `N8N_PROXY_HOPS` | n8n admin | 1 | Number of proxies in front of n8n. Keep at 1 so Railway's proxy passes real client IPs. |
| `EXECUTIONS_MODE` | n8n admin | queue | Runs workflows on separate worker services instead of in this process. |
| `N8N_USER_FOLDER` | n8n admin | /home/node/.n8n | Directory for n8n's settings and installed community nodes. Backed by the attached volume. |
| `N8N_WEBHOOK_URL` | n8n admin | - | Public base URL for test and production webhook endpoints. |
| `DB_POSTGRESDB_HOST` | n8n admin | - | Postgres hostname, taken from the bundled Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n admin | - | Postgres port, taken from the bundled Postgres service. |
| `DB_POSTGRESDB_USER` | n8n admin | (secret) | Postgres username, taken from the bundled Postgres service. |
| `EXECUTIONS_TIMEOUT` | n8n admin | -1 | Default seconds before a workflow is stopped. -1 means no limit. |
| `N8N_ENCRYPTION_KEY` | n8n admin | - | Key encrypting stored credentials. Generated once. Changing it makes all credentials unreadable. |
| `N8N_EDITOR_BASE_URL` | n8n admin | - | Public URL of the editor UI. Used in invite and password-reset links. |
| `EXECUTIONS_DATA_PRUNE` | n8n admin | true | Deletes old execution data automatically to keep the database small. |
| `QUEUE_BULL_REDIS_HOST` | n8n admin | - | Redis hostname for the job queue, taken from the bundled Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n admin | - | Redis port for the job queue, taken from the bundled Redis service. |
| `DB_POSTGRESDB_DATABASE` | n8n admin | - | Postgres database name, taken from the bundled Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n admin | (secret) | Postgres password, taken from the bundled Postgres service. |
| `EXECUTIONS_TIMEOUT_MAX` | n8n admin | 3600 | Highest timeout a workflow may set for itself, in seconds. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n admin | 336 | Age in hours after which executions are pruned. 336 is 14 days. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n admin | (secret) | Redis password for the job queue, taken from the bundled Redis service. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n admin | (secret) | Redis username for the job queue, taken from the bundled Redis service. |
| `EXECUTIONS_DATA_SAVE_ON_ERROR` | n8n admin | all | Whether to store execution data for failed runs: all or none. |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n admin | 10000 | Maximum executions kept. Older ones are pruned once this is exceeded. |
| `EXECUTIONS_DATA_SAVE_ON_SUCCESS` | n8n admin | all | Whether to store execution data for successful runs: all or none. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | n8n admin | TRUE | Required for this Alpine-based image to reach Postgres and Redis over Railway's private network. |
| `EXECUTIONS_DATA_SAVE_ON_PROGRESS` | n8n admin | false | Saves data after every node. Useful for debugging, costly in database writes. |
| `EXECUTIONS_DATA_HARD_DELETE_BUFFER` | n8n admin | 1 | Hours an execution stays recoverable after being marked for deletion. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n admin | true | Sends manual editor runs to workers too, keeping this instance responsive. |
| `EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS` | n8n admin | true | Stores data for runs started manually from the editor. |
| `EXECUTIONS_DATA_PRUNE_HARD_DELETE_INTERVAL` | n8n admin | 15 | Minutes between passes that permanently remove marked executions. |
| `EXECUTIONS_DATA_PRUNE_SOFT_DELETE_INTERVAL` | n8n admin | 60 | Minutes between passes that mark expired executions for deletion. |
| `REDISHOST` | redis for n8n | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | redis for n8n | 6379 | Port that Redis listens on |
| `REDISUSER` | redis for n8n | default | Username for authenticating with Redis |
| `REDIS_URL` | redis for n8n | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | redis for n8n | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | redis for n8n | (secret) | Randomly generated password for authenticating with Redis |
| `REDIS_PUBLIC_URL` | redis for n8n | - | Same Redis over Railway's public TCP proxy, for connecting from outside the project. |
| `POSTGRES_DB` | postgres for n8n | main | Default database created when image is started. |
| `DATABASE_URL` | postgres for n8n | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | postgres for n8n | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | postgres for n8n | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | postgres for n8n | - | Same database over Railway's public TCP proxy, for connecting from outside the project. |

## Configuration

- **Start command:** `n8n worker`
- **Healthcheck:** `/healthz/readiness`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-production-starter-with-workers)
