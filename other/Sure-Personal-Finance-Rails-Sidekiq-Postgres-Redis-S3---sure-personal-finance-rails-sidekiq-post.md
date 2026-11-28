# Deploy Sure Personal Finance (Rails, Sidekiq, Postgres, Redis, S3) on Railway

Community fork of Maybe Finance: net worth, budgets, transactions, AI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-personal-finance-rails-sidekiq-post)

## About

Sure is an open-source personal finance app, the community-maintained fork of Maybe Finance. It tracks net worth, accounts, investments, budgets and transactions, with rules, imports and an optional AI assistant. This template runs the complete self-hosted stack on Railway with your owner account created at the first start.

Sure is a Ruby on Rails application. Running it properly takes a Puma web process, a Sidekiq worker for account syncs, market data, imports and scheduled jobs, Postgres, Redis, and file storage shared by web and worker. On a fresh install anyone who opens the sign-up page can create the first (super admin) account. This community template pins the official 0.7.6-hotfix.2 image, runs web and worker as separate services, stores uploads in a Railway Bucket (Railway volumes cannot be shared between services), generates the Rails and Active Record encryption keys, and creates the owner from your email and a generated password before the web server starts. New sign-ups then need an invitation or invite code.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | [baranberkay96/sure-finance-railway](https://github.com/baranberkay96/sure-finance-railway) (branch: main) (root: /services/sure) | Worker |
| Sure | [baranberkay96/sure-finance-railway](https://github.com/baranberkay96/sure-finance-railway) (branch: main) (root: /services/sure) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Worker | 3000 | Port of the worker's private /healthz. |
| `DB_HOST` | Worker | - | Postgres host (private network). |
| `DB_PORT` | Worker | - | Postgres port. |
| `RAILS_ENV` | Worker | production | Rails environment. |
| `REDIS_URL` | Worker | - | Redis for Sidekiq and the cache. |
| `APP_DOMAIN` | Worker | - | Public host name (links in mails). |
| `POSTGRES_DB` | Worker | - | Postgres database. |
| `SELF_HOSTED` | Worker | true | Self-hosted mode (no billing, local settings). |
| `POSTGRES_USER` | Worker | (secret) | Postgres user. |
| `SECRET_KEY_BASE` | Worker | (secret) | Same Rails secret as the web service. |
| `GENERIC_S3_BUCKET` | Worker | - | Bucket name. |
| `GENERIC_S3_REGION` | Worker | - | Bucket region. |
| `POSTGRES_PASSWORD` | Worker | (secret) | Postgres password. |
| `RAILS_MAX_THREADS` | Worker | 3 | Threads per process (also the DB pool size). |
| `GENERIC_S3_ENDPOINT` | Worker | - | Bucket S3 endpoint. |
| `OPENAI_ACCESS_TOKEN` | Worker | (secret) | Same as the web service. |
| `SECURITIES_PROVIDER` | Worker | yahoo_finance | Stock prices source (yahoo_finance or twelve_data). |
| `ACTIVE_STORAGE_SERVICE` | Worker | generic_s3 | File uploads go to the Railway Bucket. |
| `EXCHANGE_RATE_PROVIDER` | Worker | yahoo_finance | Exchange rates source (yahoo_finance needs no key; twelve_data needs TWELVE_DATA_API_KEY). |
| `GENERIC_S3_ACCESS_KEY_ID` | Worker | - | Bucket access key. |
| `GENERIC_S3_FORCE_PATH_STYLE` | Worker | false | Railway Buckets use virtual-hosted-style URLs. |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Worker | (secret) | Bucket secret key. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Worker | - | Same as the web service. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Worker | - | Same as the web service. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Worker | - | Same as the web service. |
| `PORT` | Sure | 3000 | Port Puma listens on; the public domain points here. |
| `DB_HOST` | Sure | - | Postgres host (private network). |
| `DB_PORT` | Sure | - | Postgres port. |
| `RAILS_ENV` | Sure | production | Rails environment. |
| `REDIS_URL` | Sure | - | Redis for Sidekiq and the cache. |
| `APP_DOMAIN` | Sure | - | Public host name used in links and mails. Change it with a custom domain. |
| `POSTGRES_DB` | Sure | - | Postgres database. |
| `SELF_HOSTED` | Sure | true | Self-hosted mode (no billing, local settings). |
| `POSTGRES_USER` | Sure | (secret) | Postgres user. |
| `RAILS_FORCE_SSL` | Sure | false | Railway's edge terminates TLS; keep false so the healthcheck works. |
| `SECRET_KEY_BASE` | Sure | (secret) | Rails secret (sessions, signed data). Never change it after the first start. |
| `ONBOARDING_STATE` | Sure | invite_only | Sign-up: invite_only (default), closed, or open. The owner can change it in the app. |
| `RAILS_ASSUME_SSL` | Sure | true | Treat requests as HTTPS (secure cookies, https links). |
| `SURE_OWNER_EMAIL` | Sure | - | Email you log in with; the owner (super admin) is created with it on the first start. |
| `GENERIC_S3_BUCKET` | Sure | - | Bucket name. |
| `GENERIC_S3_REGION` | Sure | - | Bucket region. |
| `POSTGRES_PASSWORD` | Sure | (secret) | Postgres password. |
| `RAILS_MAX_THREADS` | Sure | 3 | Threads per process (also the DB pool size). |
| `GENERIC_S3_ENDPOINT` | Sure | - | Bucket S3 endpoint. |
| `OPENAI_ACCESS_TOKEN` | Sure | (secret) | Optional: OpenAI API key for the AI assistant and auto-categorisation. |
| `SECURITIES_PROVIDER` | Sure | yahoo_finance | Stock prices source (yahoo_finance or twelve_data). |
| `SURE_OWNER_PASSWORD` | Sure | (secret) | Owner password (12-72 chars), applied at every start: change it here, not in the app. |
| `ACTIVE_STORAGE_SERVICE` | Sure | generic_s3 | File uploads go to the Railway Bucket. |
| `EXCHANGE_RATE_PROVIDER` | Sure | yahoo_finance | Exchange rates source (yahoo_finance needs no key; twelve_data needs TWELVE_DATA_API_KEY). |
| `GENERIC_S3_ACCESS_KEY_ID` | Sure | - | Bucket access key. |
| `REQUIRE_EMAIL_CONFIRMATION` | Sure | false | Email confirmation needs SMTP; off by default. |
| `GENERIC_S3_FORCE_PATH_STYLE` | Sure | false | Railway Buckets use virtual-hosted-style URLs. |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Sure | (secret) | Bucket secret key. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Sure | - | Encrypts provider tokens and MFA secrets. Never change it. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Sure | - | Deterministic encryption key. Never change it. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Sure | - | Encryption key derivation salt. Never change it. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (Sure uses the PG* variables). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Sure (cache, Sidekiq). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |

## Configuration

- **Start command:** `/railway/railway-start.sh worker`
- **Healthcheck:** `/healthz`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Tags:** sure, maybe-finance, personal-finance, budgeting, net-worth · **Languages:** Shell, Ruby, Dockerfile

[View on Railway →](https://railway.com/deploy/sure-personal-finance-rails-sidekiq-post)
