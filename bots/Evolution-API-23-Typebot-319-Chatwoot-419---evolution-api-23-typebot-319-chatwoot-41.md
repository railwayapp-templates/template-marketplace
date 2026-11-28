# Deploy Evolution API 2.3 + Typebot 3.19 + Chatwoot 4.19 on Railway

WhatsApp bot first, human second: Evolution API + Typebot + Chatwoot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-23-typebot-319-chatwoot-41)

## About

Evolution API + Typebot + Chatwoot is WhatsApp support where a bot answers first and a person takes over. Evolution API connects a WhatsApp number by scanning a QR code, with no Meta Business approval. Typebot runs your no-code flow, and Chatwoot is the team inbox where agents see every message, including the bot's answers. When an agent replies, the bot pauses for that contact.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. On one instance it runs both integrations: incoming messages start or continue a Typebot flow through the Typebot viewer, every message and every bot answer is pushed into a Chatwoot inbox, and agent replies come back through the inbox webhook. Typebot is a builder and a viewer (Next.js) with Postgres, Redis and a bucket; Chatwoot is Rails with Sidekiq, pgvector Postgres and Redis.

This template deploys all three on Railway's private network, each app with its own PostgreSQL and Redis (12 services and a bucket). The Chatwoot admin and its API token are created at deploy time, and the Typebot viewer URL and Chatwoot URL, account id and token are filled in as variables on Evolution API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Typebot Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| typebot-viewer | `baptistearno/typebot-viewer:3.19` | Web service |
| Chatwoot Redis | `redis:8.2.11-alpine` | Database |
| Typebot Redis | `redis:8.12` | Database |
| mailpit | `axllent/mailpit:v1.34` | Web service |
| Chatwoot Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| Evolution Redis | `redis:8.12` | Database |
| typebot-builder | `baptistearno/typebot-builder:3.19` | Web service |
| files | `rclone/rclone:1.76.0` | Web service |
| Chatwoot | `chatwoot/chatwoot:v4.19.1-ce` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Typebot Postgres | railway | Database name |
| `DATABASE_URL` | Typebot Postgres | - | Private connection URL |
| `POSTGRES_USER` | Typebot Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Typebot Postgres | (secret) | Postgres password (generated) |
| `PORT` | typebot-viewer | 3000 | Port the viewer listens on |
| `S3_SSL` | typebot-viewer | true | Connect to the bucket over HTTPS |
| `HOSTNAME` | typebot-viewer | 0.0.0.0 | Listen on all interfaces |
| `REDIS_URL` | typebot-viewer | - | Redis connection; family=0 enables Railway's IPv6 private network |
| `S3_BUCKET` | typebot-viewer | - | Railway Bucket (auto-configured) |
| `S3_REGION` | typebot-viewer | - | Railway Bucket (auto-configured) |
| `SMTP_HOST` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `SMTP_PORT` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `ADMIN_EMAIL` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `S3_ENDPOINT` | typebot-viewer | - | Railway Bucket endpoint (auto-configured). The start command removes https:// because Typebot expects a host name |
| `SMTP_SECURE` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `DATABASE_URL` | typebot-viewer | - | Postgres connection (auto-configured) |
| `NEXTAUTH_URL` | typebot-viewer | - | Public URL of the builder (auto-configured) |
| `S3_ACCESS_KEY` | typebot-viewer | - | Railway Bucket (auto-configured) |
| `S3_SECRET_KEY` | typebot-viewer | (secret) | Railway Bucket (auto-configured) |
| `SMTP_PASSWORD` | typebot-viewer | (secret) | Shared with typebot-builder (auto-configured) |
| `SMTP_USERNAME` | typebot-viewer | (secret) | Shared with typebot-builder (auto-configured) |
| `SMTP_IGNORE_TLS` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `ENCRYPTION_SECRET` | typebot-viewer | (secret) | Shared with typebot-builder (auto-configured) |
| `NEXT_PUBLIC_SMTP_FROM` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `NEXT_PUBLIC_VIEWER_URL` | typebot-viewer | - | Public URL of this viewer (auto-configured) |
| `S3_PUBLIC_CUSTOM_DOMAIN` | typebot-viewer | - | Public URL for uploaded images and files: the files service, because Railway Buckets are private (auto-configured) |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `REDISHOST` | Chatwoot Redis | - | Private host |
| `REDISPORT` | Chatwoot Redis | 6379 | Port |
| `REDISUSER` | Chatwoot Redis | default | User |
| `REDIS_URL` | Chatwoot Redis | - | Private connection string |
| `REDIS_PASSWORD` | Chatwoot Redis | (secret) | Redis password (generated) |
| `REDISHOST` | Typebot Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Typebot Redis | 6379 | Redis port |
| `REDISUSER` | Typebot Redis | default | Redis user |
| `REDIS_URL` | Typebot Redis | - | Private connection URL |
| `REDISPASSWORD` | Typebot Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Typebot Redis | (secret) | Redis password (generated) |
| `PORT` | mailpit | 8025 | Port of the Mailpit web page |
| `MP_UI_AUTH` | mailpit | - | Login for the Mailpit web page (auto-configured) |
| `MP_DATABASE` | mailpit | /data/mailpit.db | Keep caught emails on the volume |
| `MP_SMTP_AUTH` | mailpit | - | SMTP login Typebot uses (auto-configured) |
| `MP_MAX_MESSAGES` | mailpit | 500 | Keep at most this many emails |
| `MP_UI_BIND_ADDR` | mailpit | [::]:8025 | Web page address |
| `MAILPIT_PASSWORD` | mailpit | (secret) | Password for the Mailpit web page, user admin (generated) |
| `MP_SMTP_BIND_ADDR` | mailpit | [::]:1025 | SMTP address on the private network |
| `MP_SMTP_AUTH_ALLOW_INSECURE` | mailpit | true | Allow SMTP login without TLS on the private network |
| `POSTGRES_DB` | Chatwoot Postgres | chatwoot | Database name |
| `DATABASE_URL` | Chatwoot Postgres | - | Private connection string |
| `POSTGRES_USER` | Chatwoot Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Chatwoot Postgres | (secret) | Database password (generated) |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `TYPEBOT_URL` | Evolution API | - | Public URL of the Typebot viewer (auto-configured). Paste it as the Typebot URL when you attach a bot; Evolution API itself does not read it |
| `CHATWOOT_URL` | Evolution API | - | Private Chatwoot URL to paste as the Chatwoot URL of an instance. Evolution API itself does not read it (auto-configured) |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `CHATWOOT_TOKEN` | Evolution API | (secret) | Chatwoot admin API token to paste into an instance. Evolution API itself does not read it (auto-configured) |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `TYPEBOT_ENABLED` | Evolution API | true | Turn on the Typebot integration (Integrations > Typebot in the manager, /typebot/* in the API) |
| `CHATWOOT_ENABLED` | Evolution API | true | Turn on the Chatwoot integration (Integrations > Chatwoot in the manager, /chatwoot/* in the API) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `CHATWOOT_ACCOUNT_ID` | Evolution API | 1 | Chatwoot account id to paste into an instance (the account created at deploy time is 1). Evolution API itself does not read it |
| `TYPEBOT_API_VERSION` | Evolution API | latest | Typebot chat API: latest = /api/v1/typebots/{id}/startChat (Typebot 2.x and 3.x). Keep latest |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `CHATWOOT_IMPORT_DATABASE_CONNECTION_URI` | Evolution API | - | Chatwoot's Postgres, for importing WhatsApp contacts and history into Chatwoot and de-duplicating messages (auto-configured) |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |
| `REDISHOST` | Evolution Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Evolution Redis | 6379 | Redis port |
| `REDISUSER` | Evolution Redis | default | Redis user |
| `REDIS_URL` | Evolution Redis | - | Private connection URL |
| `REDISPASSWORD` | Evolution Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Evolution Redis | (secret) | Redis password (generated) |
| `PORT` | typebot-builder | 3000 | Port the builder listens on |
| `S3_SSL` | typebot-builder | true | Connect to the bucket over HTTPS |
| `HOSTNAME` | typebot-builder | 0.0.0.0 | Listen on all interfaces |
| `REDIS_URL` | typebot-builder | - | Redis connection; family=0 enables Railway's IPv6 private network |
| `S3_BUCKET` | typebot-builder | - | Railway Bucket (auto-configured) |
| `S3_REGION` | typebot-builder | - | Railway Bucket (auto-configured) |
| `SMTP_HOST` | typebot-builder | - | SMTP server for sign-in links. Default: the Mailpit service. Replace with your provider to send real emails |
| `SMTP_PORT` | typebot-builder | 1025 | SMTP port |
| `ADMIN_EMAIL` | typebot-builder | - | Your email. You sign in with it; it gets the admin role and the unlimited plan |
| `S3_ENDPOINT` | typebot-builder | - | Railway Bucket endpoint (auto-configured). The start command removes https:// because Typebot expects a host name |
| `SMTP_SECURE` | typebot-builder | false | Use TLS from the start (true for port 465) |
| `DATABASE_URL` | typebot-builder | - | Postgres connection (auto-configured) |
| `NEXTAUTH_URL` | typebot-builder | - | Public URL of the builder (auto-configured). Change it if you add a custom domain |
| `S3_ACCESS_KEY` | typebot-builder | - | Railway Bucket (auto-configured) |
| `S3_SECRET_KEY` | typebot-builder | (secret) | Railway Bucket (auto-configured) |
| `SMTP_PASSWORD` | typebot-builder | (secret) | SMTP password (generated for Mailpit) |
| `SMTP_USERNAME` | typebot-builder | (secret) | SMTP user |
| `DISABLE_SIGNUP` | typebot-builder | true | Only ADMIN_EMAIL and invited people can create an account. Set to false to let anyone sign up |
| `SMTP_IGNORE_TLS` | typebot-builder | true | Don't upgrade to TLS (Mailpit on the private network). Set to false for a real provider |
| `ENCRYPTION_SECRET` | typebot-builder | (secret) | Encrypts credentials stored by Typebot (generated, 32 characters). Never change after first deploy |
| `NEXT_PUBLIC_SMTP_FROM` | typebot-builder | - | Sender of emails |
| `DEFAULT_WORKSPACE_PLAN` | typebot-builder | UNLIMITED | Plan for new workspaces. UNLIMITED unlocks all features on your own server |
| `NEXT_PUBLIC_VIEWER_URL` | typebot-builder | - | Public URL where your bots run (auto-configured) |
| `S3_PUBLIC_CUSTOM_DOMAIN` | typebot-builder | - | Public URL for uploaded images and files: the files service, because Railway Buckets are private (auto-configured) |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | typebot-builder | 10 | Largest file a bot user can upload, in MB |
| `PORT` | files | 8080 | Port the file server listens on |
| `BUCKET` | files | - | Railway Bucket name (auto-configured) |
| `RCLONE_S3_REGION` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_ENDPOINT` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_PROVIDER` | files | Other | S3-compatible storage |
| `RCLONE_S3_ACCESS_KEY_ID` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_SECRET_ACCESS_KEY` | files | (secret) | Railway Bucket (auto-configured) |
| `PORT` | Chatwoot | 3000 | Port the Rails server listens on |
| `NODE_ENV` | Chatwoot | production | Node environment |
| `LOG_LEVEL` | Chatwoot | info | Log level |
| `RAILS_ENV` | Chatwoot | production | Rails environment |
| `REDIS_URL` | Chatwoot | - | Redis URL for Sidekiq, Action Cable and cache (auto-configured) |
| `ADMIN_NAME` | Chatwoot | Admin | Display name of the admin account |
| `ADMIN_EMAIL` | Chatwoot | admin@example.com | Email of the admin account created on the first start. You sign in with it; change it to your own before deploying |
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
token = ENV['ADMIN_ACCESS_TOKEN'].to_s.strip
if token.empty?
  puts 'chatwoot-setup: ADMIN_ACCESS_TOKEN not set, leaving the API access token unchanged'
else
  user = User.find_by(email: email) || SuperAdmin.order(:id).first
  if user.nil?
    puts 'chatwoot-setup: no admin user found, API access token not set'
  elsif user.access_token&.token == token
    puts "chatwoot-setup: API access token of #{user.email} matches ADMIN_ACCESS_TOKEN"
  else
    (user.access_token || AccessToken.create!(owner: user)).update!(token: token)
    puts "chatwoot-setup: set API access token of #{user.email} from ADMIN_ACCESS_TOKEN"
  end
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
 | Start script: prepares the database, creates the admin account on the first start, sets the admin API token from ADMIN_ACCESS_TOKEN, closes the public onboarding page, then runs Sidekiq and Rails |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Rails secret for sessions and signed cookies (generated). Don't change it after the first deploy |
| `INSTALLATION_ENV` | Chatwoot | docker | Tells Chatwoot it runs from the Docker image |
| `POSTGRES_DATABASE` | Chatwoot | - | Postgres database (from the Postgres service) |
| `POSTGRES_PASSWORD` | Chatwoot | (secret) | Postgres password (from the Postgres service) |
| `POSTGRES_USERNAME` | Chatwoot | (secret) | Postgres user (from the Postgres service) |
| `RAILS_MAX_THREADS` | Chatwoot | 5 | Puma threads (and web DB pool size) |
| `ADMIN_ACCESS_TOKEN` | Chatwoot | (secret) | API access token of the admin user (generated). Set on every start, so Evolution API can be linked with it right after deploy. Change it here, not in the Chatwoot profile page |
| `RAILS_LOG_TO_STDOUT` | Chatwoot | true | Send logs to Railway's log viewer |
| `SIDEKIQ_CONCURRENCY` | Chatwoot | 10 | Sidekiq worker threads (and worker DB pool size) |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | Where attachments are stored. local = the volume on this service. To use S3 instead, see Chatwoot's storage docs |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Chatwoot | - | Encrypts sensitive columns such as 2FA secrets (generated). Don't change it after the first deploy |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Chatwoot | - | Deterministic encryption key (generated). Don't change it after the first deploy |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Chatwoot | - | Encryption key derivation salt (generated). Don't change it after the first deploy |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "export S3_ENDPOINT=${S3_ENDPOINT#https://} && exec ./viewer-entrypoint.sh"`
- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "exec redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Healthcheck:** `/livez`
- **Healthcheck:** `/`
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Start command:** `/bin/sh -c "export S3_ENDPOINT=${S3_ENDPOINT#https://} && exec ./builder-entrypoint.sh"`
- **Healthcheck:** `/signin`
- **Start command:** `/bin/sh -c "echo ok | rclone rcat :s3:$BUCKET/public/healthz && exec rclone serve http :s3:$BUCKET/public --addr :$PORT --baseurl /public --read-only --disable-dir-list --disable-zip"`
- **Healthcheck:** `/public/healthz`
- **Start command:** `/bin/sh -c "printenv CHATWOOT_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api`
- **Volume:** `/app/storage`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-23-typebot-319-chatwoot-41)
