# Deploy Evolution API 2.3 + n8n 2.50 on Railway

WhatsApp automations and AI agents: Evolution API 2.3 + n8n in queue mode

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-23-n8n-247)

## About

Evolution API + n8n gives you WhatsApp automations and AI agents. n8n is a workflow automation tool with AI Agent, LLM and 400+ app nodes; Evolution API connects a WhatsApp number by scanning a QR code, like WhatsApp Web, with no Meta Business approval. Each message to your number calls an n8n workflow, and the workflow's answer goes back to the chat.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. Its n8n integration posts every incoming message to an n8n webhook with the text, the contact and a session ID, and sends the workflow's `output` back. n8n needs PostgreSQL, and for production it runs in queue mode: the main instance serves the editor and webhooks, Redis holds the job queue, workers run the executions, and task runners run Code nodes in a separate container.

This template deploys the whole stack on Railway's private network: Evolution API with its own PostgreSQL and Redis, and n8n main, worker and task runner with their own PostgreSQL and Redis. Evolution API calls n8n and n8n calls Evolution API over private addresses that are already filled in as variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| n8n-runner | `n8nio/runners:2.50.3` | Worker |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n Redis | `redis:8.12` | Database |
| Evolution Redis | `redis:8.12` | Database |
| n8n Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n-worker | `n8nio/n8n:2.50.3` | Worker |
| n8n | `n8nio/n8n:2.50.3` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `N8N_ENABLED` | Evolution API | true | Turn on the n8n integration (Integrations > n8n in the manager, /n8n/* in the API) |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |
| `GENERIC_TIMEZONE` | n8n-runner | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-runner | (secret) | Shared with n8n-worker (auto-configured) |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-runner | - | Shared with n8n-worker (auto-configured) |
| `N8N_RUNNERS_MAX_CONCURRENCY` | n8n-runner | 5 | Code node tasks run at the same time |
| `N8N_RUNNERS_TASK_BROKER_URI` | n8n-runner | - | Task broker on n8n-worker (auto-configured) |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | n8n-runner | 15 | Seconds of idle time before the runner processes stop (restarted on demand) |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | n8n Redis | - | Private host name (auto-configured) |
| `REDISPORT` | n8n Redis | 6379 | Redis port |
| `REDISUSER` | n8n Redis | default | Redis user |
| `REDIS_URL` | n8n Redis | - | Private connection URL |
| `REDISPASSWORD` | n8n Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | n8n Redis | (secret) | Redis password (generated) |
| `REDISHOST` | Evolution Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Evolution Redis | 6379 | Redis port |
| `REDISUSER` | Evolution Redis | default | Redis user |
| `REDIS_URL` | Evolution Redis | - | Private connection URL |
| `REDISPASSWORD` | Evolution Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Evolution Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | n8n Postgres | railway | Database name |
| `DATABASE_URL` | n8n Postgres | - | Private connection URL |
| `POSTGRES_USER` | n8n Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | n8n Postgres | (secret) | Postgres password (generated) |
| `PORT` | n8n-worker | 5678 | Health check port |
| `DB_TYPE` | n8n-worker | postgresdb | n8n database type |
| `WEBHOOK_URL` | n8n-worker | - | Public webhook base, for resume URLs (auto-configured) |
| `EXECUTIONS_MODE` | n8n-worker | queue | Queue mode: the main instance enqueues executions in Redis, n8n-worker runs them |
| `GENERIC_TIMEZONE` | n8n-worker | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_MODE` | n8n-worker | external | Code nodes run in the n8n-runner service |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | n8n Postgres private host (auto-configured) |
| `DB_POSTGRESDB_PORT` | n8n-worker | - | n8n Postgres port (auto-configured) |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | n8n Postgres user (auto-configured) |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Shared with n8n (auto-configured) |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | n8n Redis private host (auto-configured) |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | - | n8n Redis port (auto-configured) |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - | n8n Postgres database (auto-configured) |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | n8n Postgres password (auto-configured) |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-worker | (secret) | Shared secret between n8n-worker and n8n-runner (generated) |
| `N8N_DIAGNOSTICS_ENABLED` | n8n-worker | false | Send anonymous telemetry to n8n |
| `N8N_RUNNERS_BROKER_PORT` | n8n-worker | 5679 | Task broker port |
| `QUEUE_HEALTH_CHECK_PORT` | n8n-worker | 5678 | Health check port |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-worker | 300 | Seconds before a Code node task is stopped (also used by n8n-runner) |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | n8n Redis password (auto-configured) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-worker | (secret) | n8n Redis user (auto-configured) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | Serve /healthz for the Railway healthcheck |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-worker | true | Resolve the Redis host over IPv4 and IPv6 (Railway private network) |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n-worker | true | Reinstall community nodes installed from the UI after a redeploy (n8n has no volume) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n-worker | true | Allow installing unverified community nodes from the UI (default changes to false in a future n8n version) |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | n8n-worker | :: | Task broker listens on the private network |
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
| `WEBHOOK_URL` | n8n | - | Public base URL of webhooks (auto-configured) |
| `N8N_PROTOCOL` | n8n | https | Public protocol |
| `N8N_PROXY_HOPS` | n8n | 1 | Trust one proxy hop (Railway edge) for client IPs |
| `EXECUTIONS_MODE` | n8n | queue | Queue mode: the main instance enqueues executions in Redis, n8n-worker runs them |
| `GENERIC_TIMEZONE` | n8n | - | Timezone for Schedule triggers, e.g. Europe/Berlin (default UTC) |
| `N8N_RUNNERS_MODE` | n8n | internal | Main runs no executions (all offloaded); its built-in JavaScript runner is a fallback only |
| `EVOLUTION_API_KEY` | n8n | (secret) | Evolution API global key (apikey header) to paste into an n8n credential (auto-configured) |
| `EVOLUTION_API_URL` | n8n | - | Private Evolution API URL to paste into HTTP Request nodes or an Evolution credential (auto-configured) |
| `DB_POSTGRESDB_HOST` | n8n | - | n8n Postgres private host (auto-configured) |
| `DB_POSTGRESDB_PORT` | n8n | - | n8n Postgres port (auto-configured) |
| `DB_POSTGRESDB_USER` | n8n | (secret) | n8n Postgres user (auto-configured) |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts stored credentials; shared with n8n-worker. Never change it after the first deploy |
| `N8N_OWNER_PASSWORD` | n8n | (secret) | Owner password (generated). Read it here after deploy. Change it here, not in the n8n UI: the owner is reset from these variables on every start |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public editor URL (auto-configured) |
| `PRIVATE_WEBHOOK_URL` | n8n | - | Private webhook base for Evolution API. Use <this><path> as Webhook URL in Evolution's n8n integration (auto-configured) |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | n8n Redis private host (auto-configured) |
| `QUEUE_BULL_REDIS_PORT` | n8n | - | n8n Redis port (auto-configured) |
| `DB_POSTGRESDB_DATABASE` | n8n | - | n8n Postgres database (auto-configured) |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | n8n Postgres password (auto-configured) |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | Send anonymous telemetry to n8n |
| `N8N_INSTANCE_OWNER_EMAIL` | n8n | admin@example.com | Email of the n8n owner account, created at deploy time. You log in with it; change it to your own before deploying |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | n8n Redis password (auto-configured) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n | (secret) | n8n Redis user (auto-configured) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n | true | Serve /healthz for the Railway healthcheck |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n | true | Resolve the Redis host over IPv4 and IPv6 (Railway private network) |
| `N8N_INSTANCE_OWNER_LAST_NAME` | n8n | Owner | Owner last name |
| `N8N_INSTANCE_OWNER_FIRST_NAME` | n8n | Instance | Owner first name |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n | true | Reinstall community nodes installed from the UI after a redeploy (n8n has no volume) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | true | Allow installing unverified community nodes from the UI (default changes to false in a future n8n version) |
| `N8N_INSTANCE_OWNER_MANAGED_BY_ENV` | n8n | true | Create and keep the owner account from N8N_INSTANCE_OWNER_EMAIL / N8N_OWNER_PASSWORD on every start. Set false to manage the owner in the UI |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n | true | Run manual executions on n8n-worker too, so Code nodes always use n8n-runner |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `tini -- n8n worker`
- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -c "printenv N8N_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-23-n8n-247)
