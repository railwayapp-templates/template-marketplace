# Deploy n8n on Railway

Queue-mode n8n [Nov'26]: main, worker, Redis, Postgres. All images pinned.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-queue-stack)

## About

n8n is a fair-code workflow automation platform and the leading self-hosted alternative to Zapier — same visual canvas, 400+ integrations, no per-task billing, no data leaving your infrastructure. Most self-hosted n8n runs as one container serving the editor, webhooks and executions alike, which holds until a single slow run freezes the UI. This template wires n8n in queue mode across four services with generated secrets and private networking configured, so you get a production execution tier on your first deploy.

**The encryption key is the trap that bites everyone.** `N8N_ENCRYPTION_KEY` must be byte-identical across every n8n service. Get it wrong and nothing fails at deploy — the editor loads, workflows save, then executions fail at runtime with decryption errors that look like an API problem.

**Queue mode cannot run on SQLite.** Single-container guides call the database optional. Here it isn't — the main process and worker need a shared durable store, so Postgres is mandatory.

**Execution history grows without limit by default.** n8n keeps every run, binary payloads included, until told otherwise. A busy instance fills a volume in weeks, so set pruning early.

**Production webhooks break without an explicit public URL.** n8n builds webhook URLs from its host config. Left unset it hands out localhost addresses nothing external can reach, and the failure is silent — the workflow never fires.

**n8n is memory-bound before it is CPU-bound.** Four vCPU with 8 GB beats eight vCPU with 4 GB. Budget 512 MB–1 GB per worker and add RAM or replicas rather than cores.

**Typical cost: ~$15–25/month** at light traffic, on Railway's rates of $10/GB/month RAM, $20/vCPU/month CPU and $0.15/GB/month volumes. Cost scales with worker replicas, not workflow count.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n | `ghcr.io/n8n-io/n8n` | Web service |
| Redis | `redis:8.2` | Database |
| n8n-runner | `ghcr.io/n8n-io/runners` | Worker |
| n8n-worker | `ghcr.io/n8n-io/n8n` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `TZ` | n8n | UTC | Time zone of the container. |
| `PORT` | n8n | 5678 | Port n8n listens on inside the container; the Railway domain points here. Leave it at 5678. |
| `DB_TYPE` | n8n | postgresdb | Tells n8n to store data in PostgreSQL. |
| `N8N_HOST` | n8n | - | Public domain of n8n, without https://. |
| `N8N_PORT` | n8n | 5678 | Port the n8n editor listens on. |
| `N8N_PROTOCOL` | n8n | https | Scheme used in public links; https on Railway. |
| `NODE_OPTIONS` | n8n | --max-old-space-size=2048 | Node.js flags; sets n8n's memory limit to 2 GB. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n; Railway's edge is one. |
| `EXECUTIONS_MODE` | n8n | queue | queue sends workflow runs to the n8n-worker service through Redis. |
| `N8N_WEBHOOK_URL` | n8n | - | Public base address n8n uses in webhook URLs. Update it for a custom domain. |
| `GENERIC_TIMEZONE` | n8n | UTC | Time zone for schedule and cron triggers. |
| `N8N_RUNNERS_MODE` | n8n | external | external runs Code nodes in the separate n8n-runner service. |
| `N8N_SECURE_COOKIE` | n8n | true | Sends the login cookie over HTTPS only. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private address of the Postgres service, filled in automatically. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Postgres port. Leave it at 5432. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user from the Postgres service, filled in automatically. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Generated key that encrypts saved credentials. Never change it once in use. |
| `N8N_LISTEN_ADDRESS` | n8n | :: | Address the n8n web server binds to; :: works with Railway's private network. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public address of the n8n editor, used in links and emails. |
| `QUEUE_BULL_REDIS_DB` | n8n | 0 | Redis database number for the job queue. |
| `DB_POSTGRESDB_SCHEMA` | n8n | public | Postgres schema n8n uses. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Deletes old execution history automatically. |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | Private address of the Redis service, filled in automatically. |
| `QUEUE_BULL_REDIS_PORT` | n8n | 6379 | Redis port. Leave it at 6379. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database name from the Postgres service, filled in automatically. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password from the Postgres service, filled in automatically. |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n | (secret) | Generated token that runners use to connect to the task broker. |
| `DB_POSTGRESDB_POOL_SIZE` | n8n | 4 | Most Postgres connections n8n opens. |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | Turns off usage reporting to n8n. |
| `N8N_RUNNERS_BROKER_PORT` | n8n | 5679 | Port of the task broker that runners connect to. |
| `N8N_NATIVE_PYTHON_RUNNER` | n8n | true | Allows Python in Code nodes. |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n | 300 | Longest a Code node may run, in seconds. |
| `N8N_HIRING_BANNER_ENABLED` | n8n | false | Hides n8n's hiring message in the browser console. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | Redis password from the Redis service, filled in automatically. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n | (secret) | Redis user from the Redis service, filled in automatically. |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n | true | Lets n8n reach Redis over IPv6, which Railway's private network uses. |
| `N8N_SSRF_PROTECTION_ENABLED` | n8n | true | Stops workflows from calling private network addresses. |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | n8n | true | Code nodes can't read environment variables. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n | database | Stores files from workflows in Postgres so workers can share them. |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | n8n | 30 | Seconds n8n waits for running work before shutting down. |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n | true | Reinstalls community nodes on start if they're missing. |
| `N8N_GIT_NODE_DISABLE_BARE_REPOS` | n8n | true | Stops the Git node from opening bare repositories. |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | false | Only verified community nodes can be installed. |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | n8n | :: | Address the task broker binds to; :: lets runners connect privately. |
| `N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES` | n8n | 1000 | Most files the Compression node will read from one archive. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n | true | Test runs from the editor also go to the workers. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n | true | Keeps n8n's settings file readable only by its owner. |
| `N8N_BINARY_DATA_DATABASE_MAX_FILE_SIZE` | n8n | 256 | Largest file stored in the database, in MiB. |
| `N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES` | n8n | 268435456 | Largest total size the Compression node will unpack, in bytes. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `TZ` | n8n-runner | UTC | Time zone of the runner container. |
| `GENERIC_TIMEZONE` | n8n-runner | UTC | Time zone used inside Code nodes. |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-runner | (secret) | Same runner token as the n8n service, referenced automatically. |
| `N8N_RUNNERS_MAX_CONCURRENCY` | n8n-runner | 5 | Code tasks this runner handles at once. |
| `N8N_RUNNERS_TASK_BROKER_URI` | n8n-runner | - | Private address of the n8n-worker's task broker that this runner connects to. |
| `N8N_RUNNERS_LAUNCHER_LOG_LEVEL` | n8n-runner | info | How much the runner launcher logs. |
| `N8N_RUNNERS_MAX_OLD_SPACE_SIZE` | n8n-runner | 1024 | Memory limit for each JavaScript runner, in MB. |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | n8n-runner | 0 | 0 keeps runners running instead of stopping when idle. |
| `N8N_RUNNERS_LAUNCHER_HEALTH_CHECK_PORT` | n8n-runner | 5680 | Port for the launcher's health check. |
| `TZ` | n8n-worker | UTC | Time zone of the worker container. |
| `PORT` | n8n-worker | 5678 | Port the worker listens on inside the container. Leave it at 5678. |
| `DB_TYPE` | n8n-worker | postgresdb | Worker reads and writes the same PostgreSQL database as n8n. |
| `NODE_OPTIONS` | n8n-worker | --max-old-space-size=2048 | Node.js flags; sets the worker's memory limit to 2 GB. |
| `EXECUTIONS_MODE` | n8n-worker | queue | queue makes this service pick up workflow runs from Redis. |
| `N8N_WEBHOOK_URL` | n8n-worker | - | Public address of the main n8n service, used in webhook links. |
| `GENERIC_TIMEZONE` | n8n-worker | UTC | Time zone for schedules the worker runs. |
| `N8N_RUNNERS_MODE` | n8n-worker | external | external sends Code nodes to the n8n-runner service. |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | Private address of the Postgres service, filled in automatically. |
| `DB_POSTGRESDB_PORT` | n8n-worker | 5432 | Postgres port used by the worker. Leave it at 5432. |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | Postgres user from the Postgres service, filled in automatically. |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Same encryption key as the n8n service, so workers can read credentials. |
| `N8N_LISTEN_ADDRESS` | n8n-worker | :: | Address the worker binds to; :: works with Railway's private network. |
| `N8N_EDITOR_BASE_URL` | n8n-worker | - | Public address of the main n8n editor, for links the worker creates. |
| `QUEUE_BULL_REDIS_DB` | n8n-worker | 0 | Redis database number of the job queue; matches the n8n service. |
| `DB_POSTGRESDB_SCHEMA` | n8n-worker | public | Postgres schema; matches the n8n service. |
| `EXECUTIONS_DATA_PRUNE` | n8n-worker | true | Old execution history is cleaned up automatically. |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | Private address of the Redis service, filled in automatically. |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | 6379 | Redis port used by the worker. Leave it at 6379. |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - | Postgres database name from the Postgres service, filled in automatically. |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | Postgres password from the Postgres service, filled in automatically. |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-worker | (secret) | Same runner token as the n8n service, so runners can connect to this worker. |
| `DB_POSTGRESDB_POOL_SIZE` | n8n-worker | 4 | Most Postgres connections each worker opens. |
| `N8N_DIAGNOSTICS_ENABLED` | n8n-worker | false | No usage reporting from the worker. |
| `N8N_RUNNERS_BROKER_PORT` | n8n-worker | 5679 | Port of this worker's task broker for runners. |
| `QUEUE_HEALTH_CHECK_PORT` | n8n-worker | 5678 | Port for the worker's health endpoint. |
| `N8N_NATIVE_PYTHON_RUNNER` | n8n-worker | true | Python Code nodes are allowed on the worker. |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-worker | 300 | Longest a Code node may run on the worker, in seconds. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | Redis password from the Redis service, filled in automatically. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-worker | (secret) | Redis user from the Redis service, filled in automatically. |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | Turns on the worker's health endpoint. |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-worker | true | Lets the worker reach Redis over IPv6 on Railway's private network. |
| `N8N_SSRF_PROTECTION_ENABLED` | n8n-worker | true | Workflows on the worker can't call private network addresses. |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | n8n-worker | true | Code nodes on the worker can't read environment variables. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n-worker | database | Workflow files are kept in Postgres, shared with the n8n service. |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | n8n-worker | 30 | Seconds the worker waits for running jobs before stopping. |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n-worker | true | Missing community nodes are reinstalled when the worker starts. |
| `N8N_GIT_NODE_DISABLE_BARE_REPOS` | n8n-worker | true | The Git node may not open bare repositories on the worker. |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n-worker | false | Unverified community nodes stay blocked. |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | n8n-worker | :: | Address the worker's task broker binds to; :: lets runners connect. |
| `N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES` | n8n-worker | 1000 | Limit on files read from one archive. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n-worker | true | The worker also runs test executions from the editor. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n-worker | true | The worker's settings file stays private to its owner. |
| `N8N_BINARY_DATA_DATABASE_MAX_FILE_SIZE` | n8n-worker | 256 | Largest workflow file kept in the database, in MiB. |
| `N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES` | n8n-worker | 268435456 | Limit on unpacked archive size, in bytes. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-queue-stack)
