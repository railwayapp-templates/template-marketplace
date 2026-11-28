# Deploy Sure 0.7.6 on Railway

Self-hosted personal finance and budgeting app, with worker and bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-076)

## About

Sure is an open-source personal finance app, the community successor of Maybe Finance. Track bank, investment, crypto, property and loan accounts in one place, see your net worth, set budgets and goals, categorise transactions with rules or AI, and import CSV files. Your financial data stays on your own server.

Sure is a Rails app that runs as a web server plus a Sidekiq worker. It keeps data in PostgreSQL, queues jobs in Redis and stores receipts and imports as files that both processes must reach. In production it needs fixed secrets shared by web and worker, HTTPS behind the proxy and a pinned version, because Sure migrates the database on start. On a fresh install, the first person to sign up becomes the admin.

This template creates your owner account at deploy, keeps sign-ups closed, and runs Sure with its worker, PostgreSQL, Redis and a Railway Bucket on Railway's private network, with every secret generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Sure Worker | `ghcr.io/we-promise/sure:0.7.6-hotfix.1` | Worker |
| Sure | `ghcr.io/we-promise/sure:0.7.6-hotfix.1` | Web service |
| Redis | `redis:8.12` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_HOST` | Sure Worker | - | Postgres host (auto-configured) |
| `DB_PORT` | Sure Worker | - | Postgres port (auto-configured) |
| `REDIS_URL` | Sure Worker | - | Redis URL for Sidekiq and the cache (auto-configured) |
| `SMTP_PORT` | Sure Worker | - | Same as on the Sure service |
| `APP_DOMAIN` | Sure Worker | - | Public domain of Sure (auto-configured) |
| `POSTGRES_DB` | Sure Worker | - | Postgres database (auto-configured) |
| `SELF_HOSTED` | Sure Worker | true | Self-hosted mode (keep true) |
| `EMAIL_SENDER` | Sure Worker | - | Same as on the Sure service |
| `OPENAI_MODEL` | Sure Worker | - | Same as on the Sure service |
| `SMTP_ADDRESS` | Sure Worker | - | Same as on the Sure service |
| `POSTGRES_USER` | Sure Worker | (secret) | Postgres user (auto-configured) |
| `SMTP_PASSWORD` | Sure Worker | (secret) | Same as on the Sure service |
| `SMTP_USERNAME` | Sure Worker | (secret) | Same as on the Sure service |
| `OPENAI_URI_BASE` | Sure Worker | - | Same as on the Sure service |
| `RAILS_FORCE_SSL` | Sure Worker | - | Same as on the Sure service |
| `SECRET_KEY_BASE` | Sure Worker | (secret) | Same as on the Sure service |
| `ONBOARDING_STATE` | Sure Worker | - | Same as Sure |
| `RAILS_ASSUME_SSL` | Sure Worker | - | Same as on the Sure service |
| `SMTP_TLS_ENABLED` | Sure Worker | - | Same as on the Sure service |
| `GENERIC_S3_BUCKET` | Sure Worker | - | Bucket name (auto-configured) |
| `GENERIC_S3_REGION` | Sure Worker | - | Bucket region (auto-configured) |
| `POSTGRES_PASSWORD` | Sure Worker | (secret) | Postgres password (auto-configured) |
| `GENERIC_S3_ENDPOINT` | Sure Worker | - | Bucket endpoint (auto-configured) |
| `OPENAI_ACCESS_TOKEN` | Sure Worker | (secret) | Same as on the Sure service |
| `SECURITIES_PROVIDER` | Sure Worker | - | Same as on the Sure service |
| `ACTIVE_STORAGE_SERVICE` | Sure Worker | - | Same as on the Sure service |
| `EXCHANGE_RATE_PROVIDER` | Sure Worker | - | Same as on the Sure service |
| `GENERIC_S3_ACCESS_KEY_ID` | Sure Worker | - | Bucket access key (auto-configured) |
| `POSTHOG_FEEDBACK_ENABLED` | Sure Worker | - | Same as on the Sure service |
| `GENERIC_S3_FORCE_PATH_STYLE` | Sure Worker | - | Same as on the Sure service |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Sure Worker | (secret) | Bucket secret key (auto-configured) |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Sure Worker | - | Same as on the Sure service |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Sure Worker | - | Same as on the Sure service |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Sure Worker | - | Same as on the Sure service |
| `PORT` | Sure | 3000 | Puma port |
| `DB_HOST` | Sure | - | Postgres host (auto-configured) |
| `DB_PORT` | Sure | - | Postgres port (auto-configured) |
| `REDIS_URL` | Sure | - | Redis URL for Sidekiq and the cache (auto-configured) |
| `SMTP_PORT` | Sure | 465 | Optional: SMTP port |
| `APP_DOMAIN` | Sure | - | Public domain, used in email links (auto-configured) |
| `OWNER_EMAIL` | Sure | admin@example.com | Email of the owner (super admin) account, created on first start. You log in with it; set your own |
| `POSTGRES_DB` | Sure | - | Postgres database (auto-configured) |
| `SELF_HOSTED` | Sure | true | Self-hosted mode (keep true) |
| `EMAIL_SENDER` | Sure | - | Optional: From address for emails |
| `OPENAI_MODEL` | Sure | - | Optional: model name, e.g. gpt-4.1 (leave empty for the default) |
| `SMTP_ADDRESS` | Sure | - | Optional: SMTP host, needed for password reset and invitation emails |
| `POSTGRES_USER` | Sure | (secret) | Postgres user (auto-configured) |
| `SMTP_PASSWORD` | Sure | (secret) | Optional: SMTP password |
| `SMTP_USERNAME` | Sure | (secret) | Optional: SMTP user |
| `OWNER_PASSWORD` | Sure | (secret) | Owner password (generated). Read it here after deploy; used only when the owner is created |
| `OPENAI_URI_BASE` | Sure | - | Optional: OpenAI-compatible endpoint, e.g. an OpenRouter or Ollama URL |
| `RAILS_FORCE_SSL` | Sure | true | Redirect to HTTPS and set secure cookies |
| `SECRET_KEY_BASE` | Sure | (secret) | Signs sessions and derives encryption (generated). Never change after first deploy |
| `ONBOARDING_STATE` | Sure | closed | Who can sign up: closed (default), invite_only (invited family members) or open (anyone) |
| `RAILS_ASSUME_SSL` | Sure | true | Railway's proxy terminates TLS |
| `SMTP_TLS_ENABLED` | Sure | true | Optional: use TLS for SMTP |
| `GENERIC_S3_BUCKET` | Sure | - | Bucket name (auto-configured) |
| `GENERIC_S3_REGION` | Sure | - | Bucket region (auto-configured) |
| `POSTGRES_PASSWORD` | Sure | (secret) | Postgres password (auto-configured) |
| `GENERIC_S3_ENDPOINT` | Sure | - | Bucket endpoint (auto-configured) |
| `OPENAI_ACCESS_TOKEN` | Sure | (secret) | Optional: OpenAI API key for the AI assistant, rules and auto-categorisation (costs money) |
| `SECURITIES_PROVIDER` | Sure | yahoo_finance | Stock prices provider: yahoo_finance (no key) or twelve_data |
| `SURE_OWNER_SETUP_RB` | Sure | email = ENV["OWNER_EMAIL"].to_s.strip.downcase
password = ENV["OWNER_PASSWORD"].to_s
begin
  if email.empty? || password.length < 8
    puts "owner-setup: skipped: OWNER_EMAIL or OWNER_PASSWORD not set"
  elsif User.exists?
    puts "owner-setup: skipped: users already exist"
  else
    ActiveRecord::Base.transaction do
      User.lock_first_user_role!
      User.create!(email: email, password: password, password_confirmation: password,
                   role: :super_admin, family: Family.new)
    end
    puts "owner-setup: created super admin " + email
  end
rescue => e
  puts "owner-setup: failed: " + e.class.name + ": " + e.message
end
 | Script run on start to create the owner on first start (do not change) |
| `ACTIVE_STORAGE_SERVICE` | Sure | generic_s3 | Store uploads in the Railway Bucket so web and worker share them |
| `EXCHANGE_RATE_PROVIDER` | Sure | yahoo_finance | Exchange rates provider: yahoo_finance (no key) or twelve_data |
| `GENERIC_S3_ACCESS_KEY_ID` | Sure | - | Bucket access key (auto-configured) |
| `POSTHOG_FEEDBACK_ENABLED` | Sure | false | Anonymous product-improvement monitoring sent to the Sure team (true to turn on) |
| `GENERIC_S3_FORCE_PATH_STYLE` | Sure | true | Path-style bucket URLs |
| `GENERIC_S3_SECRET_ACCESS_KEY` | Sure | (secret) | Bucket secret key (auto-configured) |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Sure | - | Encrypts stored API keys and tokens (generated). Never change after first deploy |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Sure | - | Deterministic encryption key (generated). Never change after first deploy |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Sure | - | Encryption key derivation salt (generated). Never change after first deploy |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Start command:** `/rails/bin/docker-entrypoint bundle exec sidekiq`
- **Start command:** `/bin/bash -c "printenv SURE_OWNER_SETUP_RB > /tmp/owner-setup.rb && ./bin/rails db:prepare && ./bin/rails runner /tmp/owner-setup.rb; exec /rails/bin/docker-entrypoint ./bin/rails server"`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/sure-076)
