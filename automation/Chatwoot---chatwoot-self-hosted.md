# Deploy Chatwoot on Railway

Self-hosted Chatwoot: live chat, email, WhatsApp. Intercom alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-self-hosted)

## About

![Chatwoot shared inbox with live chat, email and social conversations](https://raw.githubusercontent.com/chatwoot/chatwoot/develop/.github/screenshots/header.png)

Chatwoot is the open-source customer support platform with **38,000+ GitHub stars**: one inbox for website live chat, email, WhatsApp, Instagram, Facebook, Telegram and more. Intercom starts at $29 per seat per month and Zendesk Suite at $55 — self-host Chatwoot on Railway for ~$15–25/month with unlimited agents, and keep every customer conversation in your own database.

---

Production Chatwoot needs a Rails server, a Sidekiq worker, PostgreSQL, Redis, TLS, migrations on every upgrade and encryption keys that match across processes. On a VPS that means Docker Compose, Nginx and Certbot, plus manual upgrades.

On Railway, Chatwoot gets an HTTPS domain, `FRONTEND_URL` points at it automatically, secrets and encryption keys are generated at deploy time and shared with SideKiq, and migrations run as a pre-deploy step.

**Outgoing email needs the Railway Pro plan.** Chatwoot sends email (agent invites, password resets, the email channel, notifications) over SMTP, and Railway blocks outbound SMTP on the Hobby plan. Live chat and social channels work on any plan.

Typical cost: **~$15–25/month** on Railway for a small team, with no per-agent fees. Intercom starts at $29 per seat and Zendesk Suite Team at $55 per agent (billed annually) — a 5-agent team pays $145–$275 every month before AI add-ons.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chatwoot | `chatwoot/chatwoot:latest` | Web service |
| SideKiq | `chatwoot/chatwoot:latest` | Database |
| PgVector | `pgvector/pgvector:pg18` | Database |
| Redis | `redis:8.2.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Chatwoot | 3000 | Port Chatwoot listens on inside the container; the Railway domain points here. Leave it at 3000. |
| `NODE_ENV` | Chatwoot | production | Node.js mode for Chatwoot's frontend assets; keep production. |
| `FORCE_SSL` | Chatwoot | false | Keep false: Railway already serves Chatwoot over HTTPS. |
| `LOG_LEVEL` | Chatwoot | info | How much Chatwoot writes to the logs (info). Use debug when troubleshooting. |
| `RAILS_ENV` | Chatwoot | production | Rails mode for the Chatwoot web app; keep production. |
| `REDIS_URL` | Chatwoot | - | Redis connection string from the Redis service, filled in automatically over the private network. |
| `FRONTEND_URL` | Chatwoot | - | Public HTTPS address of Chatwoot, built from the Railway domain. Change it if you add a custom domain. |
| `POSTGRES_HOST` | Chatwoot | - | Private address of the PgVector service (pgvector Postgres), filled in automatically. |
| `POSTGRES_PORT` | Chatwoot | - | pgvector Postgres port from the PgVector service, filled in automatically. |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Generated key that signs Chatwoot sessions and cookies. Keep it unchanged. |
| `INSTALLATION_ENV` | Chatwoot | docker | Tells Chatwoot it runs from its Docker image. Leave it as docker. |
| `POSTGRES_SSLMODE` | Chatwoot | require | Connects to Postgres over SSL. Keep require. |
| `POSTGRES_DATABASE` | Chatwoot | - | pgvector Postgres database name from the PgVector service, filled in automatically. |
| `POSTGRES_PASSWORD` | Chatwoot | (secret) | pgvector Postgres password from the PgVector service, filled in automatically. |
| `POSTGRES_USERNAME` | Chatwoot | (secret) | pgvector Postgres user from the PgVector service, filled in automatically. |
| `DATABASE_SSL_VERIFY` | Chatwoot | false | Skips certificate checks for the private Postgres connection, which uses a self-signed certificate. |
| `RAILS_LOG_TO_STDOUT` | Chatwoot | true | Sends Chatwoot's logs to Railway's log view. Keep true. |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | Where uploaded files and attachments are kept; local uses the service's disk. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Chatwoot | - | Generated main key for encrypting sensitive database fields. Never change it once data exists. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Chatwoot | - | Generated key for encrypted fields that still need to be searchable. Never change it once data exists. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Chatwoot | - | Generated salt used to derive the encryption keys. Never change it once data exists. |
| `LOG_LEVEL` | SideKiq | info | How much Chatwoot writes to the logs (info). Use debug when troubleshooting. |
| `RAILS_ENV` | SideKiq | production | Runtime environment for Chatwoot; keep it as production. |
| `REDIS_URL` | SideKiq | - | Redis connection string from the Redis service, filled in automatically over the private network. |
| `FRONTEND_URL` | SideKiq | - | Public address of Chatwoot, copied from the Chatwoot service for links in emails. |
| `POSTGRES_HOST` | SideKiq | - | Private address of the PgVector service (pgvector Postgres), filled in automatically. |
| `POSTGRES_PORT` | SideKiq | - | pgvector Postgres port from the PgVector service, filled in automatically. |
| `SECRET_KEY_BASE` | SideKiq | (secret) | Same session key as the Chatwoot service, referenced automatically. |
| `INSTALLATION_ENV` | SideKiq | docker | Same as the Chatwoot service: running from the Docker image. |
| `POSTGRES_SSLMODE` | SideKiq | require | The worker connects to Postgres over SSL. Keep require. |
| `POSTGRES_DATABASE` | SideKiq | - | pgvector Postgres database name from the PgVector service, filled in automatically. |
| `POSTGRES_PASSWORD` | SideKiq | (secret) | pgvector Postgres password from the PgVector service, filled in automatically. |
| `POSTGRES_USERNAME` | SideKiq | (secret) | pgvector Postgres user from the PgVector service, filled in automatically. |
| `DATABASE_SSL_VERIFY` | SideKiq | false | Skips certificate checks for the private Postgres connection, as on the Chatwoot service. |
| `RAILS_LOG_TO_STDOUT` | SideKiq | true | Sends the background worker's logs to Railway's log view. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | SideKiq | - | Same main encryption key as the Chatwoot service, referenced automatically. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | SideKiq | - | Same searchable-field key as the Chatwoot service, referenced automatically. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | SideKiq | - | Same key-derivation salt as the Chatwoot service, referenced automatically. |
| `POSTGRES_DB` | PgVector | railway | Database created on initialization |
| `DATABASE_URL` | PgVector | - | Public Postgres connection string |
| `POSTGRES_USER` | PgVector | (secret) | Default Postgres admin username |
| `PGHOST_PRIVATE` | PgVector | - | Internal Postgres hostname |
| `PGPORT_PRIVATE` | PgVector | 5432 | Internal Postgres port |
| `POSTGRES_PASSWORD` | PgVector | (secret) | Generated password for Postgres user |
| `DATABASE_URL_PRIVATE` | PgVector | - | Internal Postgres connection string |
| `REDISHOST` | Redis | - | Internal hostname for Redis |
| `REDISPORT` | Redis | 6379 | Default Redis server port |
| `REDISUSER` | Redis | default | Redis authentication username |
| `REDIS_URL` | Redis | - | Internal Redis connection URI |
| `REDISPASSWORD` | Redis | (secret) | Redis password alias variable |
| `REDIS_PASSWORD` | Redis | (secret) | Password for Redis authentication |
| `REDIS_PUBLIC_URL` | Redis | - | External Redis connection string |

## Configuration

- **Start command:** `bundle exec rails s -p 3000 -b 0.0.0.0`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Start command:** `bundle exec sidekiq -C config/sidekiq.yml`
- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/chatwoot-self-hosted)
