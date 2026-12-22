# Deploy WhatsApp Helpdesk (Chatwoot + Evolution API) on Railway

WhatsApp team inbox: Chatwoot + Evolution API, pre-wired and pinned

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatsapp-helpdesk-chatwoot-evolution-api)

## About

A shared team inbox for WhatsApp in one click. This template deploys **Chatwoot** (open-source alternative to Zendesk and Intercom) and **Evolution API** (WhatsApp gateway) together on Railway's private network, already connected, with a pgvector Postgres database, Redis and a built-in background worker.

Four services: Chatwoot (web server plus its Sidekiq background worker in one service, auto-restarted), Evolution API, Postgres 17 with pgvector, and Redis (cache and job queue). Every secret is generated at deploy time. Chatwoot and Evolution share one database: Chatwoot uses the `public` schema and Evolution uses its own `evolution_api` schema, so you only have one database to back up. Versions are pinned and tested (Chatwoot v4.21.0 CE, Evolution API v2.3.8), so a new upstream release can't break your install overnight.

**Why this template**
- pgvector Postgres, so Chatwoot v4 migrations don't fail on a plain Postgres
- The Sidekiq worker runs inside the Chatwoot service, so emails, notifications and automations actually run
- Evolution API is pre-wired to Chatwoot, including WhatsApp history import
- Uses 4 services and 3 volumes, so it deploys on Trial and Free plans

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chatwoot | `chatwoot/chatwoot:v4.21.0-ce` | Web service |
| Postgres | `pgvector/pgvector:pg17` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| Redis | `redis:7-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Chatwoot | 3000 | - |
| `NODE_ENV` | Chatwoot | production | - |
| `RAILS_ENV` | Chatwoot | production | - |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Rails secret, generated |
| `INSTALLATION_ENV` | Chatwoot | docker | - |
| `POSTGRES_PASSWORD` | Chatwoot | (secret) | - |
| `POSTGRES_USERNAME` | Chatwoot | (secret) | - |
| `RAILS_LOG_TO_STDOUT` | Chatwoot | true | - |
| `ENABLE_ACCOUNT_SIGNUP` | Chatwoot | false | Set to true to let anyone sign up |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | Attachments stored on the volume |
| `POSTGRES_DB` | Postgres | chatwoot | Database shared by Chatwoot (public schema) and Evolution API (evolution_api schema) |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | Evolution API | 8080 | - |
| `LANGUAGE` | Evolution API | en | - |
| `SERVER_PORT` | Evolution API | 8080 | - |
| `DEL_INSTANCE` | Evolution API | false | - |
| `CHATWOOT_ENABLED` | Evolution API | true | Chatwoot integration on |
| `DATABASE_PROVIDER` | Evolution API | postgresql | - |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | - |
| `CACHE_REDIS_ENABLED` | Evolution API | true | - |
| `CHATWOOT_MESSAGE_READ` | Evolution API | true | - |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key: log in to /manager with this |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | - |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | - |
| `CHATWOOT_IMPORT_PLACEHOLDER_MEDIA_MESSAGE` | Evolution API | true | - |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |

## Configuration

- **Start command:** `/bin/sh -c "bundle exec rails db:chatwoot_prepare && { (while true; do bundle exec sidekiq -C config/sidekiq.yml; sleep 5; done) & exec bundle exec rails s -p 3000 -b 0.0.0.0; }"`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "redis-server --requirepass $REDIS_PASSWORD --appendonly no --save ''"`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/whatsapp-helpdesk-chatwoot-evolution-api)
