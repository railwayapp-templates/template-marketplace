# Deploy n8n + Evolution API (WhatsApp Automation Stack) on Railway

Automate WhatsApp with n8n + Evolution API. Self-hosted, no Meta approval.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-whatsapp-automation)

## About

![Evolution API, the open-source WhatsApp API](https://raw.githubusercontent.com/evolution-foundation/evolution-api/main/public/images/cover.png)

This template pairs **n8n**, the workflow automation platform with **208,000+ GitHub stars**, with **Evolution API**, the self-hosted WhatsApp API with nearly 10,000 stars. The result is a complete WhatsApp automation stack on Railway: connect a number by scanning a QR code, then build chatbots, auto-replies, AI agents and notifications in n8n's visual editor. There's no Meta Business verification, and no per-message fee like Twilio's $0.005 plus Meta charges. Both apps, Postgres and Redis run for about $8–15/month in total.

---

The official WhatsApp Business Platform means Meta business verification, approved message templates and a fee on business-initiated conversations, usually through a provider that adds its own per-message charge. That's a lot of process for a support bot, an order notification or an internal alert.

Evolution API takes a different route: it connects to WhatsApp the same way WhatsApp Web does. You link a phone by scanning a QR code, and then send and receive messages, media, groups and statuses through a REST API. n8n then becomes the brain: incoming messages trigger workflows, and workflows call Evolution API to reply. On Railway, both apps get HTTPS domains, share one Postgres and Redis over the private network, and keep their data on volumes.

**Unofficial connection, so use it responsibly.** Evolution API uses the WhatsApp Web protocol, not Meta's official API. It's well suited to support, notifications and conversations with people who message you, but bulk unsolicited messages can get a number banned. Use a dedicated number, and warm it up before heavy use.

**Set your timezone.** `TZ` and `GENERIC_TIMEZONE` on n8n default to `Asia/Jakarta`. Change both to your own zone (for example `Europe/London`) so schedules and timestamps are right.

Typical cost: **~$8–15/month** on Railway for n8n, Evolution API, Postgres and Redis, with no per-message fees.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n` | Web service |
| Redis | `redis:8.2.1` | Database |
| Evolution API | `evoapicloud/evolution-api` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | n8n | Asia/Jakarta | System timezone of the container (IANA name, e.g. Europe/London). |
| `PORT` | n8n | 5678 | Port Railway routes the public domain to; n8n listens here. |
| `DB_TYPE` | n8n | postgresdb | Database engine for n8n. postgresdb uses the Postgres service. |
| `N8N_HOST` | n8n | - | Public hostname of the n8n editor, from the Railway domain. |
| `N8N_PORT` | n8n | 5678 | Port the n8n server listens on. Keep equal to PORT. |
| `WEBHOOK_URL` | n8n | - | Public base URL for webhook and form URLs shown in n8n. |
| `N8N_PROTOCOL` | n8n | https | Protocol n8n uses when building its own URLs. |
| `N8N_LOG_LEVEL` | n8n | info | Log verbosity: error, warn, info or debug. |
| `N8N_LOG_OUTPUT` | n8n | console | Where logs go. console sends them to Railway logs. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n (Railway edge = 1). |
| `EXECUTIONS_MODE` | n8n | regular | regular runs workflows in the main process (no queue workers). |
| `GENERIC_TIMEZONE` | n8n | Asia/Jakarta | Timezone for Schedule triggers and date nodes. |
| `N8N_RUNNERS_MODE` | n8n | internal | Task runners run inside the n8n container (internal). |
| `EVOLUTION_API_KEY` | n8n | (secret) | Evolution API key, for HTTP Request nodes and credentials. |
| `EVOLUTION_API_URL` | n8n | - | Public URL of the Evolution API service, for workflows. |
| `N8N_SECURE_COOKIE` | n8n | true | Only send the login cookie over HTTPS. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private hostname of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Postgres port on the private network. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user n8n connects as. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts saved credentials. Generated; never change it. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public URL of the editor, used in emails and links. |
| `N8N_RUNNERS_ENABLED` | n8n | true | Run Code node scripts in task runners. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Delete old execution data automatically. |
| `DB_POSTGRESDB_DATABASE` | n8n | railway | Postgres database that stores n8n data. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password, referenced from the Postgres service. |
| `DB_POSTGRESDB_POOL_SIZE` | n8n | 5 | Number of Postgres connections n8n keeps open. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | Hours to keep execution data before pruning (336 = 14 days). |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | Anonymous usage telemetry to n8n. Off. |
| `N8N_HIRING_BANNER_ENABLED` | n8n | false | Show n8n's hiring banner in the editor. Off. |
| `EXECUTIONS_DATA_SAVE_ON_ERROR` | n8n | all | Save data for failed executions (all) for debugging. |
| `N8N_COMMUNITY_PACKAGES_ENABLED` | n8n | true | Allow installing community nodes, such as Evolution API nodes. |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n | 10000 | Maximum number of executions kept before pruning. |
| `EXECUTIONS_DATA_SAVE_ON_SUCCESS` | n8n | none | Save data for successful executions (none saves space). |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n | true | Require strict permissions on n8n's settings file. |
| `EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS` | n8n | true | Save data for executions run manually from the editor. |
| `N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE` | n8n | true | Let AI Agent nodes use community nodes as tools. |
| `REDISHOST` | Redis | - | Private hostname of Redis on Railway's internal network. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis ACL username. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `PORT` | Evolution API | 8080 | Port Railway routes the public domain to; Evolution API listens here. |
| `SERVER_URL` | Evolution API | - | Public URL of Evolution API, used in webhooks and the manager. |
| `N8N_ENABLED` | Evolution API | true | Enable the built-in n8n integration for instances. |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection for the cache, from the Redis service. |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database engine. postgresql uses the Postgres service. |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis as the cache for sessions and messages. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key. Send it in the apikey header. Generated. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection string, from the Postgres service. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/evolution/instances`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-whatsapp-automation)
