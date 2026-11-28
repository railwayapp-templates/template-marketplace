# Deploy Sure | Personal Finance App (Maybe Finance Successor) on Railway

Sure personal finance (Maybe fork), pinned release, owner ready on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-finance-app)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/sure-finance-app?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=sure-finance-app)

[Sure](https://github.com/we-promise/sure) is the community-maintained successor to Maybe Finance, the open-source personal finance app whose original repo was archived in 2025. It tracks net worth, accounts, transactions, budgets and investments in one place, with CSV imports, rules, and optional AI chat. This template runs a pinned Sure release with its background worker, Postgres, Redis and a Railway bucket for files, and creates your owner account on first boot so the sign-up page is never open to strangers.

Five pieces, all wired together on Railway's private network:

- **Sure**: the Rails web app. Each start runs database migrations first.
- **Worker**: Sidekiq for imports, syncs, exports and scheduled jobs, from the same image.
- **Postgres** with a volume, and **Redis** for the job queue.
- **sure-files**, a Railway bucket for uploads, institution logos and exports, so web and worker see the same files.

On first boot the web service creates the owner from `SURE_ADMIN_EMAIL` and `SURE_ADMIN_PASSWORD`, then closes public sign-ups. Invite family members from Settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Sure | `ghcr.io/two-workspaces/sure:faae21a` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.10.2-alpine` | Database |
| Worker | `ghcr.io/two-workspaces/sure:faae21a` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Sure | 3000 | Port Sure listens on - leave as is |
| `DB_HOST` | Sure | - | Postgres - private network, leave as is |
| `DB_PORT` | Sure | 5432 | Postgres port - leave as is |
| `REDIS_URL` | Sure | - | Redis for background jobs - private network, leave as is |
| `APP_DOMAIN` | Sure | - | Domain used in email links - set it to your custom domain when you add one |
| `POSTGRES_DB` | Sure | - | Postgres database - leave as is |
| `SELF_HOSTED` | Sure | true | Self-hosted mode - leave as is |
| `POSTGRES_USER` | Sure | (secret) | Postgres user - leave as is |
| `RAILS_FORCE_SSL` | Sure | false | Railway terminates TLS at its edge - leave as is |
| `SECRET_KEY_BASE` | Sure | (secret) | Signs sessions - auto-generated, keep it secret |
| `RAILS_ASSUME_SSL` | Sure | true | Secure cookies behind Railway's HTTPS proxy - leave as is |
| `SURE_ADMIN_EMAIL` | Sure | - | Your email - the owner login, created on first boot. Sign-ups are closed after that; invite others from Settings. |
| `GENERIC_S3_BUCKET` | Sure | - | Bucket name - leave as is |
| `GENERIC_S3_REGION` | Sure | - | Bucket region - leave as is |
| `POSTGRES_PASSWORD` | Sure | (secret) | Postgres password - leave as is |
| `GENERIC_S3_ENDPOINT` | Sure | - | Bucket endpoint - leave as is |
| `OPENAI_ACCESS_TOKEN` | Sure | (secret) | Optional. OpenAI key (or any OpenAI-compatible key with OPENAI_URI_BASE) for the AI chat and auto-categorization. Leave empty to run without AI. |
| `SURE_ADMIN_PASSWORD` | Sure | (secret) | Owner password, set on first boot only - copy it from here to log in, then change it in Sure |
| `ACTIVE_STORAGE_SERVICE` | Sure | generic_s3 | Uploads, logos and exports go to the sure-files bucket so web and worker share them - leave as is |
| `GENERIC_S3_ACCESS_KEY_ID` | Sure | - | Bucket key - leave as is |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Sure | (secret) | Bucket secret - leave as is |
| `POSTGRES_DB` | Postgres | sure | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |
| `DB_HOST` | Worker | - | Postgres - private network, leave as is |
| `DB_PORT` | Worker | 5432 | Postgres port - leave as is |
| `REDIS_URL` | Worker | - | Redis for background jobs - private network, leave as is |
| `POSTGRES_DB` | Worker | - | Postgres database - leave as is |
| `SELF_HOSTED` | Worker | true | Self-hosted mode - leave as is |
| `POSTGRES_USER` | Worker | (secret) | Postgres user - leave as is |
| `RAILS_FORCE_SSL` | Worker | false | Railway terminates TLS at its edge - leave as is |
| `SECRET_KEY_BASE` | Worker | (secret) | Same key as the web service - leave as is |
| `RAILS_ASSUME_SSL` | Worker | true | Secure cookies behind Railway's HTTPS proxy - leave as is |
| `GENERIC_S3_BUCKET` | Worker | - | Bucket name - leave as is |
| `GENERIC_S3_REGION` | Worker | - | Bucket region - leave as is |
| `POSTGRES_PASSWORD` | Worker | (secret) | Postgres password - leave as is |
| `GENERIC_S3_ENDPOINT` | Worker | - | Bucket endpoint - leave as is |
| `OPENAI_ACCESS_TOKEN` | Worker | (secret) | Optional. OpenAI key (or any OpenAI-compatible key with OPENAI_URI_BASE) for the AI chat and auto-categorization. Leave empty to run without AI. |
| `ACTIVE_STORAGE_SERVICE` | Worker | generic_s3 | Uploads, logos and exports go to the sure-files bucket so web and worker share them - leave as is |
| `GENERIC_S3_ACCESS_KEY_ID` | Worker | - | Bucket key - leave as is |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Worker | (secret) | Bucket secret - leave as is |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`
- **Start command:** `bundle exec sidekiq`

**Category:** Other

[View on Railway →](https://railway.com/deploy/sure-finance-app)
