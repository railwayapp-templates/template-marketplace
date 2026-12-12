# Deploy n8n 3.4 (queue mode + task runners) on Railway

n8n 3.2 queue mode: worker, task runners, owner set at deploy, Postgres 18

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-32-queue-mode-task-runners)

## About

n8n is a workflow automation tool with 400+ app nodes, AI agents, webhooks and JavaScript or Python code. This template runs n8n 3.4 the way n8n recommends for production: queue mode with a worker, Code nodes in isolated task runner containers, PostgreSQL 18 and Redis, with the owner account created at deploy time.

The main n8n instance serves the editor, REST API and webhooks and puts every execution in a Redis queue. A worker picks the executions up, manual runs from the editor included, and stores the results in PostgreSQL. Code nodes don't run inside n8n: n8n 3 deprecates the old internal runner, so JavaScript and Python run in a separate `n8nio/runners` container attached to the worker over the private network. All images are official and pinned to the same version.

n8n 3 is an early access release: n8n still marks every 3.x release as a pre-release, and its `stable` Docker tag points to 2.x. This is a separate template for trying n8n 3 and starting new projects on it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:3.4.1` | Web service |
| n8n-worker | `n8nio/n8n:3.4.1` | Worker |
| Redis | `redis:8.12` | Database |
| n8n-runner | `n8nio/runners:3.4.1` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | n8n | 5678 | n8n port |
| `DB_TYPE` | n8n | postgresdb | n8n database type |
| `N8N_HOST` | n8n | - | Public domain (auto-configured) |
| `N8N_PORT` | n8n | 5678 | n8n port |
| `N8N_RUN_SH` | n8n | if [ "$N8N_INSTANCE_OWNER_MANAGED_BY_ENV" = "true" ] && [ -n "$N8N_INSTANCE_OWNER_EMAIL" ] && [ -n "$N8N_OWNER_PASSWORD" ]; then
  N8N_INSTANCE_OWNER_PASSWORD_HASH=$(cd /usr/local/lib/node_modules/n8n && node -e 'process.stdout.write(require("bcryptjs").hashSync(process.env.N8N_OWNER_PASSWORD, 10))') || exit 1
  export N8N_INSTANCE_OWNER_PASSWORD_HASH
else
  echo "Owner not managed by env (N8N_INSTANCE_OWNER_MANAGED_BY_ENV, N8N_INSTANCE_OWNER_EMAIL or N8N_OWNER_PASSWORD not set): the owner account is created on the first visit" >&2
  export N8N_INSTANCE_OWNER_MANAGED_BY_ENV=false
fi
exec tini -- n8n start
 | Start script: hashes N8N_OWNER_PASSWORD and starts n8n (do not change) |
| `N8N_PROTOCOL` | n8n | https | Public protocol |
| `N8N_PROXY_HOPS` | n8n | 1 | Trust one proxy hop (Railway edge) for client IPs |
| `EXECUTIONS_MODE` | n8n | queue | Queue mode: main enqueues executions in Redis, n8n-worker runs them (manual runs too) |
| `N8N_WEBHOOK_URL` | n8n | - | Public base URL of webhooks (replaces WEBHOOK_URL, deprecated in n8n 3) (auto-configured) |
| `GENERIC_TIMEZONE` | n8n | - | Timezone for Schedule triggers, e.g. Europe/Berlin (default UTC) |
| `N8N_RUNNERS_MODE` | n8n | external | Task runners are external (n8n-runner on the worker). In queue mode main runs no Code nodes; this only avoids the internal-mode deprecation warning |
| `DB_POSTGRESDB_HOST` | n8n | - | Postgres private host (auto-configured) |
| `DB_POSTGRESDB_PORT` | n8n | - | Postgres port (auto-configured) |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user (auto-configured) |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts stored credentials; shared with n8n-worker. Never change it after the first deploy |
| `N8N_OWNER_PASSWORD` | n8n | (secret) | Owner password (generated). Read it here after deploy. Change it here, not in the n8n UI: the owner is reset from these variables on every start |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public editor URL (auto-configured) |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | Redis private host (auto-configured) |
| `QUEUE_BULL_REDIS_PORT` | n8n | - | Redis port (auto-configured) |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database (auto-configured) |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password (auto-configured) |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | Send anonymous telemetry to n8n |
| `N8N_INSTANCE_OWNER_EMAIL` | n8n | admin@example.com | Email of the n8n owner account, created at deploy time. You log in with it; change it to your own before deploying |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | Redis password (auto-configured) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n | (secret) | Redis user (auto-configured) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n | true | Serve /healthz for the Railway healthcheck |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n | true | Resolve the Redis host over IPv4 and IPv6 (Railway private network) |
| `N8N_INSTANCE_OWNER_LAST_NAME` | n8n | Owner | Owner last name |
| `N8N_INSTANCE_OWNER_FIRST_NAME` | n8n | Instance | Owner first name |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n | true | Reinstall community nodes installed from the UI after a redeploy (n8n has no volume) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | false | Allow installing unverified community nodes from npm (n8n 3 default false; set true to keep the 2.x behavior) |
| `N8N_INSTANCE_OWNER_MANAGED_BY_ENV` | n8n | true | Create and keep the owner account from N8N_INSTANCE_OWNER_EMAIL / N8N_OWNER_PASSWORD on every start. Set false to manage the owner in the UI |
| `PORT` | n8n-worker | 5678 | Health check port |
| `DB_TYPE` | n8n-worker | postgresdb | n8n database type |
| `EXECUTIONS_MODE` | n8n-worker | queue | Queue mode: main enqueues executions in Redis, n8n-worker runs them (manual runs too) |
| `N8N_WEBHOOK_URL` | n8n-worker | - | Public webhook base, for resume URLs (auto-configured) |
| `GENERIC_TIMEZONE` | n8n-worker | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_MODE` | n8n-worker | external | Code nodes run in a separate n8nio/runners service (internal mode is deprecated in n8n 3) |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | Postgres private host (auto-configured) |
| `DB_POSTGRESDB_PORT` | n8n-worker | - | Postgres port (auto-configured) |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | Postgres user (auto-configured) |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Shared with n8n (auto-configured) |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | Redis private host (auto-configured) |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | - | Redis port (auto-configured) |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - | Postgres database (auto-configured) |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | Postgres password (auto-configured) |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-worker | (secret) | Shared secret between n8n-worker and n8n-runner (generated) |
| `N8N_DIAGNOSTICS_ENABLED` | n8n-worker | false | Send anonymous telemetry to n8n |
| `N8N_RUNNERS_BROKER_PORT` | n8n-worker | 5679 | Task broker port |
| `QUEUE_HEALTH_CHECK_PORT` | n8n-worker | 5678 | Health check port |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-worker | 300 | Seconds before a Code node task is stopped (n8n 3 default is 60; also used by the runner) |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | Redis password (auto-configured) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-worker | (secret) | Redis user (auto-configured) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | Serve /healthz for the Railway healthcheck |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-worker | true | Resolve the Redis host over IPv4 and IPv6 (Railway private network) |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n-worker | true | Reinstall community nodes installed from the UI after a redeploy (n8n has no volume) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n-worker | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | n8n-worker | :: | Task broker listens on the private network |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `GENERIC_TIMEZONE` | n8n-runner | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-runner | (secret) | Shared with n8n-worker (auto-configured) |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-runner | - | Shared with n8n-worker (auto-configured) |
| `N8N_RUNNERS_MAX_CONCURRENCY` | n8n-runner | 5 | Code node tasks run at the same time |
| `N8N_RUNNERS_TASK_BROKER_URI` | n8n-runner | - | Task broker on n8n-worker (auto-configured) |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | n8n-runner | 15 | Seconds of idle time before the runner processes stop (restarted on demand) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Start command:** `/bin/sh -c "printenv N8N_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `tini -- n8n worker`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-32-queue-mode-task-runners)
