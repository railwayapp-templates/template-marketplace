# Deploy Evolution API 2.3 + Chatwoot 4.19 + n8n 2.50 on Railway

WhatsApp AI support desk: n8n bot answers, agents take over in Chatwoot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-23-chatwoot-419-n8n-247)

## About

Evolution API + Chatwoot + n8n is a WhatsApp AI support desk. Evolution API connects a WhatsApp number by scanning a QR code, like WhatsApp Web, with no Meta Business approval. An n8n workflow, such as an AI agent with your docs, answers each message. Every conversation, including the bot's answers, is mirrored into Chatwoot, where your agents read along and take over.

Evolution API keeps WhatsApp sessions open and exposes them as a REST API with a web manager. One instance can use two of its integrations at once: n8n gets each incoming message on a webhook and its `output` goes back to the chat, and Chatwoot gets a copy of every message in an inbox, so agent replies go back to WhatsApp. Chatwoot needs PostgreSQL with pgvector, Redis and Sidekiq. n8n runs in queue mode, with a worker and a task runner.

This template deploys all three on Railway's private network, each app with its own PostgreSQL and Redis. Logins, the Chatwoot API token and every private address are created at deploy time and filled in as variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chatwoot Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |
| Chatwoot Redis | `redis:8.2.11-alpine` | Database |
| n8n Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n-worker | `n8nio/n8n:2.50.3` | Worker |
| n8n | `n8nio/n8n:2.50.3` | Web service |
| n8n-runner | `n8nio/runners:2.50.3` | Worker |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| Evolution Redis | `redis:8.12` | Database |
| n8n Redis | `redis:8.12` | Database |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Chatwoot | `chatwoot/chatwoot:v4.19.1-ce` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Chatwoot Postgres | chatwoot | Database name |
| `DATABASE_URL` | Chatwoot Postgres | - | Private connection string |
| `POSTGRES_USER` | Chatwoot Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Chatwoot Postgres | (secret) | Database password (generated) |
| `REDISHOST` | Chatwoot Redis | - | Private host |
| `REDISPORT` | Chatwoot Redis | 6379 | Port |
| `REDISUSER` | Chatwoot Redis | default | User |
| `REDIS_URL` | Chatwoot Redis | - | Private connection string |
| `REDIS_PASSWORD` | Chatwoot Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | n8n Postgres | railway | Database name |
| `DATABASE_URL` | n8n Postgres | - | Private connection URL |
| `POSTGRES_USER` | n8n Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | n8n Postgres | (secret) | Postgres password (generated) |
| `PORT` | n8n-worker | 5678 | Health check port |
| `DB_TYPE` | n8n-worker | postgresdb | n8n database type |
| `WEBHOOK_URL` | n8n-worker | - | Public webhook base, for resume URLs (auto-configured) |
| `EXECUTIONS_MODE` | n8n-worker | queue | Queue mode: the main instance enqueues executions in Redis, n8n-worker runs them |
| `GENERIC_TIMEZONE` | n8n-worker | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_MODE` | n8n-worker | external | Code nodes run in the n8n-runner service |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | n8n Postgres private host (auto-configured) |
| `DB_POSTGRESDB_PORT` | n8n-worker | - | n8n Postgres port (auto-configured) |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | n8n Postgres user (auto-configured) |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Shared with n8n (auto-configured) |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | n8n Redis private host (auto-configured) |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | - | n8n Redis port (auto-configured) |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - | n8n Postgres database (auto-configured) |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | n8n Postgres password (auto-configured) |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-worker | (secret) | Shared secret between n8n-worker and n8n-runner (generated) |
| `N8N_DIAGNOSTICS_ENABLED` | n8n-worker | false | Send anonymous telemetry to n8n |
| `N8N_RUNNERS_BROKER_PORT` | n8n-worker | 5679 | Task broker port |
| `QUEUE_HEALTH_CHECK_PORT` | n8n-worker | 5678 | Health check port |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-worker | 300 | Seconds before a Code node task is stopped (also used by n8n-runner) |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | n8n Redis password (auto-configured) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-worker | (secret) | n8n Redis user (auto-configured) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | Serve /healthz for the Railway healthcheck |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-worker | true | Resolve the Redis host over IPv4 and IPv6 (Railway private network) |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n-worker | true | Reinstall community nodes installed from the UI after a redeploy (n8n has no volume) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n-worker | true | Allow installing unverified community nodes from the UI (default changes to false in a future n8n version) |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | n8n-worker | :: | Task broker listens on the private network |
| `PORT` | n8n | 5678 | n8n port |
| `DB_TYPE` | n8n | postgresdb | n8n database type |
| `N8N_HOST` | n8n | - | Public domain (auto-configured) |
| `N8N_PORT` | n8n | 5678 | n8n port |
| `N8N_RUN_SH` | n8n | if [ "$N8N_INSTANCE_OWNER_MANAGED_BY_ENV" = "true" ] && [ -n "$N8N_INSTANCE_OWNER_EMAIL" ] && [ -n "$N8N_OWNER_PASSWORD" ]; then
  N8N_INSTANCE_OWNER_PASSWORD_HASH=$(cd /usr/local/lib/node_modules/n8n && node -e 'process.stdout.write(require("bcryptjs").hashSync(process.env.N8N_OWNER_PASSWORD, 10))') || exit 1
  export N8N_INSTANCE_OWNER_PASSWORD_HASH
else
  echo "Owner not managed by env (N8N_INSTANCE_OWNER_MANAGED_BY_ENV, N8N_INSTANCE_OWNER_EMAIL or N8N_OWNER_PASSWORD not set): the owner account is created on the first visit" >&2
  export N8N_INSTANCE_OWNER_MANAGED_BY_ENV=false
fi
exec tini -- n8n start
 | Start script: hashes N8N_OWNER_PASSWORD and starts n8n (do not change) |
| `WEBHOOK_URL` | n8n | - | Public base URL of webhooks (auto-configured) |
| `N8N_PROTOCOL` | n8n | https | Public protocol |
| `N8N_PROXY_HOPS` | n8n | 1 | Trust one proxy hop (Railway edge) for client IPs |
| `EXECUTIONS_MODE` | n8n | queue | Queue mode: the main instance enqueues executions in Redis, n8n-worker runs them |
| `CHATWOOT_API_URL` | n8n | - | Private Chatwoot URL for HTTP Request nodes (handoff: labels, assignment, notes) (auto-configured) |
| `GENERIC_TIMEZONE` | n8n | - | Timezone for Schedule triggers, e.g. Europe/Berlin (default UTC) |
| `N8N_RUNNERS_MODE` | n8n | internal | Main runs no executions (all offloaded); its built-in JavaScript runner is a fallback only |
| `EVOLUTION_API_KEY` | n8n | (secret) | Evolution API global key (apikey header) to paste into an n8n credential (auto-configured) |
| `EVOLUTION_API_URL` | n8n | - | Private Evolution API URL to paste into HTTP Request nodes or an Evolution credential (auto-configured) |
| `CHATWOOT_API_TOKEN` | n8n | (secret) | Chatwoot admin API token (api_access_token header) to paste into an n8n credential (auto-configured) |
| `DB_POSTGRESDB_HOST` | n8n | - | n8n Postgres private host (auto-configured) |
| `DB_POSTGRESDB_PORT` | n8n | - | n8n Postgres port (auto-configured) |
| `DB_POSTGRESDB_USER` | n8n | (secret) | n8n Postgres user (auto-configured) |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts stored credentials; shared with n8n-worker. Never change it after the first deploy |
| `N8N_OWNER_PASSWORD` | n8n | (secret) | Owner password (generated). Read it here after deploy. Change it here, not in the n8n UI: the owner is reset from these variables on every start |
| `CHATWOOT_ACCOUNT_ID` | n8n | 1 | Chatwoot account id (the account created at deploy time is 1) |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public editor URL (auto-configured) |
| `PRIVATE_WEBHOOK_URL` | n8n | - | Private webhook base for Evolution API. Use <this><path> as Webhook URL in Evolution's n8n integration (auto-configured) |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | n8n Redis private host (auto-configured) |
| `QUEUE_BULL_REDIS_PORT` | n8n | - | n8n Redis port (auto-configured) |
| `DB_POSTGRESDB_DATABASE` | n8n | - | n8n Postgres database (auto-configured) |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | n8n Postgres password (auto-configured) |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | Send anonymous telemetry to n8n |
| `N8N_INSTANCE_OWNER_EMAIL` | n8n | admin@example.com | Email of the n8n owner account, created at deploy time. You log in with it; change it to your own before deploying |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | n8n Redis password (auto-configured) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n | (secret) | n8n Redis user (auto-configured) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n | true | Serve /healthz for the Railway healthcheck |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n | true | Resolve the Redis host over IPv4 and IPv6 (Railway private network) |
| `N8N_INSTANCE_OWNER_LAST_NAME` | n8n | Owner | Owner last name |
| `N8N_INSTANCE_OWNER_FIRST_NAME` | n8n | Instance | Owner first name |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n | true | Reinstall community nodes installed from the UI after a redeploy (n8n has no volume) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | true | Allow installing unverified community nodes from the UI (default changes to false in a future n8n version) |
| `N8N_INSTANCE_OWNER_MANAGED_BY_ENV` | n8n | true | Create and keep the owner account from N8N_INSTANCE_OWNER_EMAIL / N8N_OWNER_PASSWORD on every start. Set false to manage the owner in the UI |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n | true | Run manual executions on n8n-worker too, so Code nodes always use n8n-runner |
| `GENERIC_TIMEZONE` | n8n-runner | - | Shared with n8n (auto-configured) |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-runner | (secret) | Shared with n8n-worker (auto-configured) |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-runner | - | Shared with n8n-worker (auto-configured) |
| `N8N_RUNNERS_MAX_CONCURRENCY` | n8n-runner | 5 | Code node tasks run at the same time |
| `N8N_RUNNERS_TASK_BROKER_URI` | n8n-runner | - | Task broker on n8n-worker (auto-configured) |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | n8n-runner | 15 | Seconds of idle time before the runner processes stop (restarted on demand) |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `N8N_ENABLED` | Evolution API | true | Turn on the n8n integration (Integrations > n8n in the manager, /n8n/* in the API) |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `CHATWOOT_URL` | Evolution API | - | Private Chatwoot URL to paste as the Chatwoot URL of an instance. Evolution API itself does not read it (auto-configured) |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `CHATWOOT_TOKEN` | Evolution API | (secret) | Chatwoot admin API token to paste into an instance. Evolution API itself does not read it (auto-configured) |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `CHATWOOT_ENABLED` | Evolution API | true | Turn on the Chatwoot integration (Integrations > Chatwoot in the manager, /chatwoot/* in the API) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `CHATWOOT_ACCOUNT_ID` | Evolution API | 1 | Chatwoot account id to paste into an instance (the account created at deploy time is 1). Evolution API itself does not read it |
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
| `REDISHOST` | n8n Redis | - | Private host name (auto-configured) |
| `REDISPORT` | n8n Redis | 6379 | Redis port |
| `REDISUSER` | n8n Redis | default | Redis user |
| `REDIS_URL` | n8n Redis | - | Private connection URL |
| `REDISPASSWORD` | n8n Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | n8n Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |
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
- **Start command:** `/bin/sh -c "exec redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Start command:** `tini -- n8n worker`
- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -c "printenv N8N_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/`
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Start command:** `/bin/sh -c "printenv CHATWOOT_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api`
- **Volume:** `/app/storage`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-23-chatwoot-419-n8n-247)
