# Deploy Chatwoot on Railway

Open-source support inbox: live chat, email, social; private Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-4)

## About

Chatwoot is an open-source customer support inbox, an alternative to Intercom and Zendesk. It brings website live chat, email, WhatsApp, Facebook, Instagram, Telegram, SMS and API channels into one shared inbox, with agents, teams, canned replies, automations, a help center and reports.

Chatwoot is a Rails app with a Sidekiq background worker, PostgreSQL with the pgvector extension, and Redis. The database schema has to be loaded on the first start and migrated after every upgrade. A fresh install also opens a public setup page where the first visitor creates the super admin, so the admin account should exist before the URL is shared. Attachments stored on disk must be visible to both the web server and the worker: if each has its own volume, files that the worker saves (incoming email and messaging attachments) can't be served.

This template prepares the database on every start, creates your admin account at deploy and closes the setup page, keeps sign-up off, and runs Rails and Sidekiq in one service so they share the attachments volume. PostgreSQL and Redis are private, on volumes, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11-alpine` | Database |
| Chatwoot | `chatwoot/chatwoot:v4.19.1-ce` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private host |
| `REDISPORT` | Redis | 6379 | Port |
| `REDISUSER` | Redis | default | User |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | Chatwoot | 3000 | Port the Rails server listens on |
| `NODE_ENV` | Chatwoot | production | Node environment |
| `LOG_LEVEL` | Chatwoot | info | Log level |
| `RAILS_ENV` | Chatwoot | production | Rails environment |
| `REDIS_URL` | Chatwoot | - | Redis URL for Sidekiq, Action Cable and cache (auto-configured) |
| `ADMIN_NAME` | Chatwoot | Admin | Display name of the admin account |
| `ADMIN_EMAIL` | Chatwoot | - | Email of the admin account created on the first start. You sign in with it |
| `ACCOUNT_NAME` | Chatwoot | My Company | Name of the first Chatwoot account (your company or team) |
| `FRONTEND_URL` | Chatwoot | - | Public URL used in links, emails and the website widget. Change it when you add a custom domain |
| `POSTGRES_HOST` | Chatwoot | - | Postgres private host (auto-configured) |
| `POSTGRES_PORT` | Chatwoot | 5432 | Postgres port |
| `ADMIN_PASSWORD` | Chatwoot | (secret) | Password of the admin account (generated; read it here after deploy). Used only on the first start; change it later in Chatwoot |
| `DEFAULT_LOCALE` | Chatwoot | en | Default language of the dashboard and widget |
| `CHATWOOT_RUN_SH` | Chatwoot | # Chatwoot on Railway. Prepares the database (schema on first start, migrations
# after an image upgrade), creates the admin account from ADMIN_EMAIL and
# ADMIN_PASSWORD, keeps the public first-run signup page closed, then runs
# Sidekiq and the Rails server side by side so they share the storage volume.
set -eu
cd /app
log() { echo "chatwoot-setup: $*"; }
rm -f tmp/pids/server.pid

log "waiting for Postgres at $POSTGRES_HOST:$POSTGRES_PORT"
i=0
until pg_isready -q -h "$POSTGRES_HOST" -p "$POSTGRES_PORT" -U "$POSTGRES_USERNAME"; do
  i=$((i + 1))
  if [ "$i" -gt 150 ]; then log "Postgres is not reachable after 5 minutes"; exit 1; fi
  sleep 2
done

log "preparing the database"
bundle exec rails db:chatwoot_prepare

cat > /tmp/chatwoot-admin.rb <<'RUBY'
email = ENV['ADMIN_EMAIL'].to_s.strip.downcase
password = ENV['ADMIN_PASSWORD'].to_s
if SuperAdmin.exists?
  puts 'chatwoot-setup: admin account exists, leaving it unchanged'
elsif email.empty? || password.empty?
  abort 'chatwoot-setup: ADMIN_EMAIL and ADMIN_PASSWORD must be set to create the admin account'
else
  AccountBuilder.new(
    account_name: ENV.fetch('ACCOUNT_NAME', 'My Company'),
    user_full_name: ENV.fetch('ADMIN_NAME', 'Admin'),
    email: email,
    user_password: password,
    super_admin: true,
    confirmed: true
  ).perform
  puts "chatwoot-setup: created admin account #{email}"
end
# Without this the first visitor could create a second super admin on /installation/onboarding.
Redis::Alfred.delete(Redis::Alfred::CHATWOOT_INSTALLATION_ONBOARDING)
RUBY
bundle exec rails runner /tmp/chatwoot-admin.rb

log "starting Sidekiq and Rails"
bundle exec sidekiq -C config/sidekiq.yml &
SK=$!
bundle exec rails s -p "${PORT:-3000}" -b 0.0.0.0 &
RS=$!
trap 'kill -TERM "$SK" "$RS" 2>/dev/null' TERM INT
while kill -0 "$SK" 2>/dev/null && kill -0 "$RS" 2>/dev/null; do sleep 5; done
log "Sidekiq or Rails stopped; stopping the container so Railway restarts it"
kill -TERM "$SK" "$RS" 2>/dev/null || true
wait || true
exit 1
 | Start script: prepares the database, creates the admin account on the first start, closes the public onboarding page, then runs Sidekiq and Rails |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Rails secret for sessions and signed cookies (generated). Don't change it after the first deploy |
| `INSTALLATION_ENV` | Chatwoot | docker | Tells Chatwoot it runs from the Docker image |
| `POSTGRES_DATABASE` | Chatwoot | - | Postgres database (from the Postgres service) |
| `POSTGRES_PASSWORD` | Chatwoot | (secret) | Postgres password (from the Postgres service) |
| `POSTGRES_USERNAME` | Chatwoot | (secret) | Postgres user (from the Postgres service) |
| `RAILS_MAX_THREADS` | Chatwoot | 5 | Puma threads (and web DB pool size) |
| `RAILS_LOG_TO_STDOUT` | Chatwoot | true | Send logs to Railway's log viewer |
| `SIDEKIQ_CONCURRENCY` | Chatwoot | 10 | Sidekiq worker threads (and worker DB pool size) |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | Where attachments are stored. local = the volume on this service. To use S3 instead, see Chatwoot's storage docs |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Chatwoot | - | Encrypts sensitive columns such as 2FA secrets (generated). Don't change it after the first deploy |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Chatwoot | - | Deterministic encryption key (generated). Don't change it after the first deploy |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Chatwoot | - | Encryption key derivation salt (generated). Don't change it after the first deploy |
| `POSTGRES_DB` | Postgres | chatwoot | Database name |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Start command:** `/bin/sh -c "exec redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv CHATWOOT_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/chatwoot-4)
