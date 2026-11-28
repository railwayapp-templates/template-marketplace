# Deploy AI agent for WhatsApp: Chatwoot inbox + n8n workflows, ready in one click on Railway

Agente de IA en WhatsApp · Chatwoot + n8n en Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-n8n-whatsapp-ai-agent)

## About

Chatwoot + n8n is a ready-to-run stack for building AI agents on WhatsApp and other channels. Chatwoot is the open-source omnichannel inbox where your team sees and answers every conversation. n8n is the workflow engine where your AI agent, automations and integrations live. Both come pre-wired over Railway's private network.

This template deploys 7 services and 1 storage bucket:

- **Chatwoot** (web app) and **Sidekiq** (background jobs), with attachments stored in a Railway bucket
- **n8n primary** (editor and webhooks) and **n8n worker** (executions in queue mode)
- **Postgres with pgvector** for Chatwoot and a separate **Postgres** for n8n, both with volumes
- **Redis**, shared by Chatwoot (db 0) and the n8n queue (db 1), with a volume

All passwords and encryption keys are generated at deploy time. Only Chatwoot and the n8n editor get public domains; databases and Redis stay on the private network.

**Requirements:** Railway Hobby plan or higher. The stack needs about 2 GB of RAM, so it does not run on the free trial.

**After deploying:**
1. Open `https:///installation/onboarding` to create the admin account (public sign-up is disabled).
2. Open your n8n domain and create the owner account.
3. In Chatwoot, add a WhatsApp Cloud inbox with your Meta credentials, then connect an Agent Bot that points to an n8n webhook.
4. Optional: set `GENERIC_TIMEZONE` and `TZ` on both n8n services to your timezone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n-worker | `n8nio/n8n:2.46.4` | Worker |
| chatwoot | `chatwoot/chatwoot:v4.19.1` | Web service |
| n8n-primary | `n8nio/n8n:2.46.4` | Web service |
| redis | `redis:7.4-alpine` | Database |
| sidekiq | `chatwoot/chatwoot:v4.19.1` | Worker |
| postgres-n8n | `postgres:17-alpine` | Database |
| postgres-chatwoot | `pgvector/pgvector:0.8.7-pg17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | n8n-worker | UTC | Zona horaria, p. ej. America/Mexico_City |
| `DB_TYPE` | n8n-worker | postgresdb | Database engine for n8n. Keep as postgresdb. |
| `N8N_HOST` | n8n-worker | - | Public domain of the n8n editor. |
| `N8N_PORT` | n8n-worker | 5678 | Port the n8n server listens on. |
| `N8N_PROTOCOL` | n8n-worker | https | Protocol for public URLs. Keep https. |
| `EXECUTIONS_MODE` | n8n-worker | queue | Runs workflows through a Redis queue processed by the worker. |
| `N8N_WEBHOOK_URL` | n8n-worker | - | Public base URL for webhooks, e.g. Chatwoot or Meta callbacks. |
| `GENERIC_TIMEZONE` | n8n-worker | America/Guayaquil | Timezone for schedules and cron nodes, e.g. America/Mexico_City. |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | Private hostname of the n8n database. |
| `DB_POSTGRESDB_PORT` | n8n-worker | 5432 | Port of the n8n database. |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | n8n database user (reference). |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Auto-generated key that encrypts saved credentials. Never change it after first use. |
| `N8N_LISTEN_ADDRESS` | n8n-worker | :: | Listen on all interfaces, including IPv6. |
| `QUEUE_BULL_REDIS_DB` | n8n-worker | 1 | Redis database index for n8n (Chatwoot uses 0). |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | Private hostname of Redis for the execution queue. |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | 6379 | Redis port for the execution queue. |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - |  n8n database name (reference). |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | n8n database password (reference). |
| `N8N_DIAGNOSTICS_ENABLED` | n8n-worker | false | Sends anonymous usage data to n8n. Disabled by default. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) |  Redis password (reference). |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | Exposes the worker health endpoint. |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-worker | true | Lets n8n reach Redis over Railway's IPv6 private network. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n-worker | true | Enforces secure permissions on the settings file. |
| `PORT` | chatwoot | 3000 | Port Railway routes traffic to. |
| `NODE_ENV` | chatwoot | production | Node environment. Keep as production. |
| `LOG_LEVEL` | chatwoot | info | Log verbosity: debug, info, warn or error. |
| `RAILS_ENV` | chatwoot | production | Rails environment. Keep as production. |
| `REDIS_URL` | chatwoot | - | Private Redis URL used for jobs and real-time events. |
| `FRONTEND_URL` | chatwoot | - | Public URL of Chatwoot, used in links, emails and webhooks. |
| `POSTGRES_HOST` | chatwoot | - | Private hostname of the Chatwoot database. |
| `POSTGRES_PORT` | chatwoot | 5432 | Port of the Chatwoot database. |
| `REDIS_PASSWORD` | chatwoot | (secret) | Auto-generated Redis password, shared by Chatwoot and the n8n queue. |
| `STORAGE_REGION` | chatwoot | - | Bucket region (reference). |
| `SECRET_KEY_BASE` | chatwoot | (secret) | Auto-generated Rails secret. Sidekiq must use the same value (by reference). |
| `INSTALLATION_ENV` | chatwoot | docker | Tells Chatwoot it runs as a Docker installation. |
| `STORAGE_ENDPOINT` | chatwoot | - | Bucket S3 endpoint (reference). |
| `POSTGRES_DATABASE` | chatwoot | - | Chatwoot database name (reference). |
| `POSTGRES_PASSWORD` | chatwoot | (secret) | Chatwoot database password (reference). |
| `POSTGRES_USERNAME` | chatwoot | (secret) | Chatwoot database user (reference). |
| `RAILS_LOG_TO_STDOUT` | chatwoot | true | Sends logs to Railway's log viewer. |
| `STORAGE_BUCKET_NAME` | chatwoot | - | Railway bucket for attachments and avatars (reference). |
| `ENABLE_ACCOUNT_SIGNUP` | chatwoot | false | Allow public sign-ups. Keep false; create the admin at /installation/onboarding. |
| `STORAGE_ACCESS_KEY_ID` | chatwoot | - | Bucket access key, generated by Railway (reference). |
| `ACTIVE_STORAGE_SERVICE` | chatwoot | s3_compatible | Where attachments are stored. s3_compatible uses the Railway bucket. |
| `STORAGE_FORCE_PATH_STYLE` | chatwoot | false | S3 addressing style. Keep false for Railway buckets. |
| `STORAGE_SECRET_ACCESS_KEY` | chatwoot | (secret) | Bucket secret key, generated by Railway (reference). |
| `TZ` | n8n-primary | America/Guayaquil | System timezone. Use the same value as GENERIC_TIMEZONE. |
| `PORT` | n8n-primary | 5678 | Port Railway routes traffic to. |
| `DB_TYPE` | n8n-primary | postgresdb | Database engine for n8n. Keep as postgresdb. |
| `N8N_HOST` | n8n-primary | - | Public domain of the n8n editor. |
| `N8N_PORT` | n8n-primary | 5678 | Port the n8n server listens on. |
| `N8N_PROTOCOL` | n8n-primary | https | Protocol for public URLs. Keep https. |
| `N8N_PROXY_HOPS` | n8n-primary | 1 | Trust Railway's proxy for client IPs. |
| `EXECUTIONS_MODE` | n8n-primary | queue | Runs workflows through a Redis queue processed by the worker. |
| `N8N_WEBHOOK_URL` | n8n-primary | - | Public base URL for webhooks, e.g. Chatwoot or Meta callbacks. |
| `GENERIC_TIMEZONE` | n8n-primary | America/Guayaquil | Timezone for schedules and cron nodes, e.g. America/Mexico_City. |
| `DB_POSTGRESDB_HOST` | n8n-primary | - | Private hostname of the n8n database. |
| `DB_POSTGRESDB_PORT` | n8n-primary | 5432 | Port of the n8n database. |
| `DB_POSTGRESDB_USER` | n8n-primary | (secret) | n8n database user (reference). |
| `N8N_ENCRYPTION_KEY` | n8n-primary | - | Auto-generated key that encrypts saved credentials. Never change it after first use. |
| `N8N_LISTEN_ADDRESS` | n8n-primary | :: | Listen on all interfaces, including IPv6. |
| `QUEUE_BULL_REDIS_DB` | n8n-primary | 1 | Redis database index for n8n (Chatwoot uses 0). |
| `QUEUE_BULL_REDIS_HOST` | n8n-primary | - | Private hostname of Redis for the execution queue. |
| `QUEUE_BULL_REDIS_PORT` | n8n-primary | 6379 | Redis port for the execution queue. |
| `DB_POSTGRESDB_DATABASE` | n8n-primary | - | n8n database name (reference). |
| `DB_POSTGRESDB_PASSWORD` | n8n-primary | (secret) | n8n database password (reference). |
| `N8N_DIAGNOSTICS_ENABLED` | n8n-primary | false | Sends anonymous usage data to n8n. Disabled by default. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-primary | (secret) | Redis password (reference). |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-primary | true | Lets n8n reach Redis over Railway's IPv6 private network. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n-primary | true | Sends manual test runs to the worker too. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n-primary | true | Enforces secure permissions on the settings file. |
| `REDISPORT` | redis | 6379 | Port Redis listens on (private network only). |
| `REDIS_PASSWORD` | redis | (secret) | Auto-generated Redis password, shared by Chatwoot and the n8n queue. |
| `REDIS_PRIVATE_URL` | redis | - | Private connection URL for Redis, built from the password and private domain. |
| `NODE_ENV` | sidekiq | production | Node environment. Keep as production. |
| `LOG_LEVEL` | sidekiq | info | Log verbosity: debug, info, warn or error. |
| `RAILS_ENV` | sidekiq | production | Rails environment. Keep as production. |
| `REDIS_URL` | sidekiq | - | Private Redis URL used for jobs and real-time events. |
| `FRONTEND_URL` | sidekiq | - | Public URL of Chatwoot, used in links, emails and webhooks. |
| `POSTGRES_HOST` | sidekiq | - | Private hostname of the Chatwoot database. |
| `POSTGRES_PORT` | sidekiq | 5432 | Port of the Chatwoot database. |
| `REDIS_PASSWORD` | sidekiq | (secret) | Redis password (reference). |
| `STORAGE_REGION` | sidekiq | - | Bucket region (reference). |
| `SECRET_KEY_BASE` | sidekiq | (secret) | Auto-generated Rails secret. Sidekiq must use the same value (by reference). |
| `INSTALLATION_ENV` | sidekiq | docker | Tells Chatwoot it runs as a Docker installation. |
| `STORAGE_ENDPOINT` | sidekiq | - | Bucket S3 endpoint (reference). |
| `POSTGRES_DATABASE` | sidekiq | - | Chatwoot database name (reference). |
| `POSTGRES_PASSWORD` | sidekiq | (secret) | Chatwoot database password (reference). |
| `POSTGRES_USERNAME` | sidekiq | (secret) | Chatwoot database user (reference). |
| `RAILS_LOG_TO_STDOUT` | sidekiq | true | Sends logs to Railway's log viewer. |
| `STORAGE_BUCKET_NAME` | sidekiq | - | Railway bucket for attachments and avatars (reference). |
| `STORAGE_ACCESS_KEY_ID` | sidekiq | - | Bucket access key, generated by Railway (reference). |
| `ACTIVE_STORAGE_SERVICE` | sidekiq | s3_compatible | Where attachments are stored. s3_compatible uses the Railway bucket. |
| `STORAGE_FORCE_PATH_STYLE` | sidekiq | false | S3 addressing style. Keep false for Railway buckets. |
| `STORAGE_SECRET_ACCESS_KEY` | sidekiq | (secret) | Bucket secret key, generated by Railway (reference). |
| `POSTGRES_DB` | postgres-n8n | n8n | Name of the database created on first boot. |
| `POSTGRES_USER` | postgres-n8n | (secret) | Database user created on first boot. |
| `POSTGRES_PASSWORD` | postgres-n8n | (secret) | Auto-generated database password. Other services read it by reference. |
| `POSTGRES_DB` | postgres-chatwoot | chatwoot | Name of the database created on first boot. |
| `POSTGRES_USER` | postgres-chatwoot | (secret) | Database user created on first boot. |
| `POSTGRES_PASSWORD` | postgres-chatwoot | (secret) | Auto-generated database password. Other services read it by reference. |

## Configuration

- **Start command:** `n8n worker`
- **Start command:** `sh -c 'bundle exec rails db:chatwoot_prepare && exec bundle exec rails s -p 3000 -b "::"'`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthz`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --bind "* -::*" --protected-mode no'`
- **Volume:** `/data`
- **Start command:** `bundle exec sidekiq -C config/sidekiq.yml`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/chatwoot-n8n-whatsapp-ai-agent)
