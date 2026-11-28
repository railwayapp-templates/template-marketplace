# Deploy Sure Finance (w/ Storage) on Railway

Personal finance, budgets, net worth. Maybe fork, stable pin, S3 uploads

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-finance-w-storage)

## About

Sure is an open-source personal finance app, the community-maintained continuation of Maybe Finance. Track every account in one place, see your net worth over time, categorize transactions with rules, set budgets, and import history from CSV, Mint, YNAB, Actual or another Sure instance.

Sure runs as a Rails web app plus a Sidekiq worker, backed by Postgres and Redis. This template runs that exact upstream topology on the pinned stable release (0.7.6), and adds a Railway Storage Bucket for uploaded and generated files.

The bucket matters. Web and Worker are separate containers, and a Railway volume can attach to only one of them. Data exports, Sure imports, account logos, receipts and statements are written by one process and read by the other. With the bucket, both see the same files, and the files survive redeploys.

Web and Worker also share one set of secrets and encryption keys. Bank and provider credentials that you save in the web app can be decrypted by the background jobs that sync them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Web | `ghcr.io/we-promise/sure:0.7.6` | Web service |
| Postgres | `postgres:16.12` | Database |
| Redis | `redis:7.4.11` | Database |
| Worker | `ghcr.io/we-promise/sure:0.7.6` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Web | 3000 | - |
| `BINDING` | Web | :: | - |
| `DB_PORT` | Web | 5432 | - |
| `SMTP_PORT` | Web | - | Optional. SMTP port, usually 465 or 587. |
| `SELF_HOSTED` | Web | true | - |
| `EMAIL_SENDER` | Web | - | Optional. From address for outgoing mail. |
| `SMTP_ADDRESS` | Web | - | Optional. SMTP host for password resets and invites (for example smtp.resend.com). |
| `POSTGRES_USER` | Web | (secret) | - |
| `SMTP_PASSWORD` | Web | (secret) | Optional. SMTP password or API key. |
| `SMTP_USERNAME` | Web | (secret) | Optional. SMTP username. |
| `RAILS_FORCE_SSL` | Web | false | - |
| `SECRET_KEY_BASE` | Web | (secret) | Seeds Rails sessions and the Active Record encryption keys for stored provider credentials. Do not change after first boot. |
| `ONBOARDING_STATE` | Web | open | open lets anyone with the URL sign up (the first account becomes admin). Set closed or invite_only after you sign up, or change it in Settings > Self-Hosting. |
| `RAILS_ASSUME_SSL` | Web | true | - |
| `SMTP_TLS_ENABLED` | Web | true | - |
| `POSTGRES_PASSWORD` | Web | (secret) | Database password, generated per deploy. |
| `OPENAI_ACCESS_TOKEN` | Web | (secret) | Optional. OpenAI key for AI chat, auto-categorization and rules. Usage bills your OpenAI account. |
| `TWELVE_DATA_API_KEY` | Web | (secret) | Optional. Twelve Data key for exchange rates and stock prices. Also settable in Settings > Self-Hosting. |
| `ACTIVE_STORAGE_SERVICE` | Web | generic_s3 | generic_s3 stores uploads in the bundled Railway bucket so Web and Worker share them. |
| `GENERIC_S3_FORCE_PATH_STYLE` | Web | false | - |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Web | (secret) | - |
| `POSTGRES_DB` | Postgres | sure_production | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated per deploy. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated per deploy. Redis is reachable only on the private network. |
| `POSTGRES_USER` | Worker | (secret) | - |
| `SMTP_PASSWORD` | Worker | (secret) | - |
| `SMTP_USERNAME` | Worker | (secret) | - |
| `SECRET_KEY_BASE` | Worker | (secret) | Seeds Rails sessions and the Active Record encryption keys for stored provider credentials. Do not change after first boot. |
| `POSTGRES_PASSWORD` | Worker | (secret) | Database password, generated per deploy. |
| `OPENAI_ACCESS_TOKEN` | Worker | (secret) | - |
| `TWELVE_DATA_API_KEY` | Worker | (secret) | - |
| `ACTIVE_STORAGE_SERVICE` | Worker | - | generic_s3 stores uploads in the bundled Railway bucket so Web and Worker share them. |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Worker | (secret) | - |

## Configuration

- **Start command:** `/rails/bin/docker-entrypoint ./bin/rails server`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Start command:** `/rails/bin/docker-entrypoint bundle exec sidekiq`

**Category:** Other

[View on Railway →](https://railway.com/deploy/sure-finance-w-storage)
