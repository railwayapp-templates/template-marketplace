# Deploy Evolution API with Chatwoot and n8n on Railway

WhatsApp support desk: Evolution API, Chatwoot and n8n, pre-wired

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-with-chatwoot-and-n8n)

## About

Evolution API is an open-source WhatsApp API, Chatwoot is an open-source customer support inbox, and n8n is a workflow automation tool. This template deploys all three together as a self-hosted WhatsApp support desk: connect a WhatsApp number, answer customers from a shared Chatwoot inbox, and automate replies and follow-ups with n8n.

The stack runs six services on Railway's private network. Evolution API manages WhatsApp sessions and keeps them on a volume, so numbers stay paired across redeploys. Chatwoot runs as a web service plus a Sidekiq worker for background jobs, with a volume for attachments, and its database is prepared automatically before each deploy. n8n runs alongside for chatbots, CRM sync and notifications. One Postgres service with pgvector serves all three apps, each in its own database or schema, and one Redis service handles Chatwoot queues and Evolution API caching. API keys, encryption keys and database passwords are generated at deploy time. The Chatwoot integration is already enabled in Evolution API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Evolution API | `evoapicloud/evolution-api:v2.3.7` | Web service |
| Redis | `redis:8.2` | Database |
| Chatwoot | `chatwoot/chatwoot:v4.19.1` | Web service |
| n8n | `n8nio/n8n:2.45.4` | Web service |
| Postgres | `pgvector/pgvector:1.0.0-pg17` | Database |
| Sidekiq | `chatwoot/chatwoot:v4.19.1` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Evolution API | 8080 | Port Railway routes public traffic and healthchecks to. |
| `LANGUAGE` | Evolution API | en | Language for API messages, for example en or pt-BR. |
| `SERVER_URL` | Evolution API | - | Public URL of Evolution API, used in webhooks and QR code links. |
| `SERVER_PORT` | Evolution API | 8080 | Port Evolution API listens on. |
| `SERVER_TYPE` | Evolution API | http | Protocol the API listens with. Railway terminates HTTPS in front. |
| `DEL_INSTANCE` | Evolution API | false | Set to a number of minutes to auto-delete disconnected instances. false keeps them. |
| `CACHE_REDIS_URI` | Evolution API | - | Private Redis connection string. Uses database 6 to stay apart from Chatwoot. |
| `CHATWOOT_ENABLED` | Evolution API | true | Turns on the Chatwoot integration so instances can link to an inbox. |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database engine. This template uses postgresql. |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | Keep false while Redis caching is on. |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for caching and session data. |
| `CHATWOOT_MESSAGE_READ` | Evolution API | true | Mark WhatsApp messages as read when an agent replies in Chatwoot. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Generated global API key. Send it in the apikey header and use it to sign in to the manager. |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Evolution API keys in Redis. |
| `CHATWOOT_MESSAGE_DELETE` | Evolution API | true | Delete the message in Chatwoot when it is deleted on WhatsApp. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Private Postgres connection string. Evolution API uses its own schema. |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats in Postgres. |
| `CONFIG_SESSION_PHONE_NAME` | Evolution API | Chrome | Browser name shown in WhatsApp linked devices. |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store WhatsApp labels in Postgres. |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep false. Instances are stored in Postgres and on the volume. |
| `CONFIG_SESSION_PHONE_CLIENT` | Evolution API | Evolution API | Device name shown in WhatsApp linked devices. |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts in Postgres. |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone when an instance connects. |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store WhatsApp instance data in Postgres. |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates such as delivered and read. |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store incoming and outgoing messages in Postgres. |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution_railway | Name that separates this installation from others sharing a database. |
| `CHATWOOT_IMPORT_DATABASE_CONNECTION_URI` | Evolution API | - | Private connection string to the Chatwoot database, used to import contacts and history. |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | false | Keep false so instance tokens are not returned by the fetch endpoint. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | Chatwoot | 3000 | Port Railway routes public traffic and healthchecks to. |
| `NODE_ENV` | Chatwoot | production | Node environment. Keep as production. |
| `FORCE_SSL` | Chatwoot | false | Leave false. Railway terminates HTTPS in front of the service. |
| `RAILS_ENV` | Chatwoot | production | Rails environment. Keep as production. |
| `REDIS_URL` | Chatwoot | - | Private Redis connection string for Sidekiq queues and caching. |
| `FRONTEND_URL` | Chatwoot | - | Public URL of the Chatwoot dashboard, used in links and emails. |
| `POSTGRES_HOST` | Chatwoot | - | Private hostname of the Postgres service. |
| `POSTGRES_PORT` | Chatwoot | 5432 | Postgres port. |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Generated Rails secret that signs sessions and cookies. Do not change after first deploy. |
| `INSTALLATION_ENV` | Chatwoot | docker | Tells Chatwoot it runs from the Docker image. |
| `POSTGRES_DATABASE` | Chatwoot | chatwoot | Database Chatwoot creates and uses inside Postgres. |
| `POSTGRES_PASSWORD` | Chatwoot | (secret) | Postgres password, referenced from the Postgres service. |
| `POSTGRES_USERNAME` | Chatwoot | (secret) | Postgres user, referenced from the Postgres service. |
| `RAILS_LOG_TO_STDOUT` | Chatwoot | true | Sends application logs to the Railway log viewer. |
| `ENABLE_ACCOUNT_SIGNUP` | Chatwoot | false | Set to true to let anyone create an account on your Chatwoot. |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | Where attachments are stored. local uses the attached volume. |
| `PORT` | n8n | 5678 | Port Railway routes public traffic and healthchecks to. |
| `DB_TYPE` | n8n | postgresdb | Database type used by n8n. |
| `N8N_HOST` | n8n | - | Public hostname of the n8n editor. |
| `N8N_PORT` | n8n | 5678 | Port n8n listens on. |
| `WEBHOOK_URL` | n8n | - | Public base URL for webhooks on n8n versions before 2.30. |
| `N8N_PROTOCOL` | n8n | https | Protocol used in generated URLs. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of reverse proxies in front of n8n. Railway adds one. |
| `N8N_WEBHOOK_URL` | n8n | - | Public base URL for webhooks, used by Evolution API and Chatwoot. |
| `GENERIC_TIMEZONE` | n8n | UTC | Timezone for schedules, for example UTC or America/Sao_Paulo. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private hostname of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Postgres port. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user, referenced from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Generated key that encrypts stored credentials. Do not change after first deploy. |
| `N8N_LISTEN_ADDRESS` | n8n | :: | Listen on IPv4 and IPv6 for Railway networking. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public URL of the n8n editor. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database name, referenced from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password, referenced from the Postgres service. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `NODE_ENV` | Sidekiq | production | Node environment. Keep as production. |
| `FORCE_SSL` | Sidekiq | false | Leave false. Railway terminates HTTPS in front of the service. |
| `RAILS_ENV` | Sidekiq | production | Rails environment. Keep as production. |
| `REDIS_URL` | Sidekiq | - | Private Redis connection string for the Sidekiq job queues. |
| `FRONTEND_URL` | Sidekiq | - | Public URL of the Chatwoot dashboard, used in links and emails. |
| `POSTGRES_HOST` | Sidekiq | - | Private hostname of the Postgres service. |
| `POSTGRES_PORT` | Sidekiq | 5432 | Postgres port. |
| `SECRET_KEY_BASE` | Sidekiq | (secret) | Rails secret shared with the Chatwoot service. Must match it. |
| `INSTALLATION_ENV` | Sidekiq | docker | Tells Chatwoot it runs from the Docker image. |
| `POSTGRES_DATABASE` | Sidekiq | chatwoot | Database Chatwoot uses inside Postgres. |
| `POSTGRES_PASSWORD` | Sidekiq | (secret) | Postgres password, referenced from the Postgres service. |
| `POSTGRES_USERNAME` | Sidekiq | (secret) | Postgres user, referenced from the Postgres service. |
| `RAILS_LOG_TO_STDOUT` | Sidekiq | true | Sends worker logs to the Railway log viewer. |
| `ENABLE_ACCOUNT_SIGNUP` | Sidekiq | false | Set to true to let anyone create an account on your Chatwoot. |
| `ACTIVE_STORAGE_SERVICE` | Sidekiq | local | Where attachments are stored. Must match the Chatwoot service. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `bundle exec rails s -p 3000 -b ::`
- **Healthcheck:** `/api`
- **Volume:** `/app/storage`
- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `bundle exec sidekiq -C config/sidekiq.yml`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/evolution-api-with-chatwoot-and-n8n)
