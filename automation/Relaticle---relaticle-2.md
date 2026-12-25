# Deploy Relaticle on Railway

Open-source CRM for you and your AI agents, from the Relaticle team

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/relaticle-2)

## About

Relaticle is an open-source CRM for people who sell without a sales team. It keeps companies, people, opportunities, tasks and notes in one place. You can connect Claude or ChatGPT through the built-in MCP server, or ask Rela, the built-in AI assistant.

This template is made and maintained by the team that builds Relaticle. It installs three services: Relaticle 3.22.0, PostgreSQL 17 and Redis 7. The Relaticle service runs the web server, the background workers, the scheduler and live updates together.

You fill in one field, your email address. Railway generates every password and key. The database is set up on the first start, which takes about a minute.

It needs the Hobby plan or higher, because it uses three volumes. In a short test with one user it used about 1 GB of memory. That is roughly $12 of Railway usage a month.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17-alpine` | Database |
| Relaticle | `ghcr.io/relaticle/relaticle:3.22.0` | Web service |
| Redis | `redis:7-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | relaticle | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for you. |
| `PORT` | Relaticle | 8080 | Port the web server listens on. |
| `APP_ENV` | Relaticle | production | Keep production. |
| `APP_KEY` | Relaticle | - | Encryption key. Generated for you. Save a copy: without it, encrypted data in a backup cannot be read. |
| `APP_URL` | Relaticle | - | Public address. Change it if you add a custom domain. |
| `DB_HOST` | Relaticle | - | Private address of the Postgres service. |
| `DB_PORT` | Relaticle | 5432 | Postgres port. |
| `APP_NAME` | Relaticle | Relaticle | Name shown in the browser tab and in emails. |
| `APP_DEBUG` | Relaticle | false | Keep false. Debug pages show your settings to visitors. |
| `LOG_LEVEL` | Relaticle | warning | Lowest level that is logged. Use debug to see more. |
| `REDIS_HOST` | Relaticle | - | Private address of the Redis service. |
| `REDIS_PORT` | Relaticle | 6379 | Redis port. |
| `CACHE_STORE` | Relaticle | redis | Keep redis. The web server and the workers share it. |
| `DB_DATABASE` | Relaticle | - | Database name, from the Postgres service. |
| `DB_PASSWORD` | Relaticle | (secret) | Database password, from the Postgres service. |
| `DB_USERNAME` | Relaticle | (secret) | Database user, from the Postgres service. |
| `LOG_CHANNEL` | Relaticle | stderr | Sends logs to Railway's log view. |
| `MAIL_MAILER` | Relaticle | log | log sends no email. Set postmark and add POSTMARK_TOKEN to send invitations and password resets. |
| `DB_CONNECTION` | Relaticle | pgsql | Database type. |
| `TRUSTED_HOSTS` | Relaticle | localhost,healthcheck.railway.app | Extra hostnames the app accepts. Railway needs both for its health check. |
| `REDIS_PASSWORD` | Relaticle | (secret) | Redis password, from the Redis service. |
| `RELATICLE_BOOT` | Relaticle | set -eu
cd /var/www/html
test "$(id -u)" = 0
test "${RAILWAY_VOLUME_MOUNT_PATH:?}" = "$PWD/storage"
test -s storage/oauth-private.key && private=1 || private=0
test -s storage/oauth-public.key && public=1 || public=0
if [ "$private" != "$public" ]; then
    echo 'Restore both Passport key files from the same backup.' >&2
    exit 1
fi
sed -i 's|http://reverb:8080|http://127.0.0.1:8081|; /resolver 127\.0\.0\.11 /d' /etc/nginx/server-opts.d/reverb.conf
grep -qF 'http://127.0.0.1:8081' /etc/nginx/server-opts.d/reverb.conf
service() {
    dir=/etc/services.d/$1
    mkdir -p "$dir"
    printf '%s\n' '#!/bin/sh' "exec /command/s6-setuidgid www-data php /var/www/html/artisan $2" > "$dir/run"
    chmod 755 "$dir/run"
}
worker() {
    service "$1" "queue:work $2 --queue=$3 --tries=$4 --timeout=$5 --memory=256 --max-time=3600 --sleep=2"
}
worker jobs redis default 1 60
worker emails redis emails-priority,emails-bulk 3 120
worker files redis imports,enrichment 2 300
worker mailbox redis emails-sync,emails-import 3 330
worker chat redis-chat chat 1 130
service scheduler schedule:work
service reverb 'reverb:start --host=127.0.0.1 --port=8081'
cat > /etc/entrypoint.d/60-first-user.sh <<'SH'
#!/bin/sh
set -e
[ -n "${FIRST_USER_EMAIL:-}" ] && [ -n "${FIRST_USER_PASSWORD:-}" ] || exit 0
users=$(php -r '$e = getenv(); $db = new PDO("pgsql:host={$e["DB_HOST"]};port={$e["DB_PORT"]};dbname={$e["DB_DATABASE"]}", $e["DB_USERNAME"], $e["DB_PASSWORD"], [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]); echo $db->query("select count(*) from users")->fetchColumn();')
[ "$users" = 0 ] || exit 0
/command/s6-setuidgid www-data php /var/www/html/artisan make:filament-user --panel=app --name="${FIRST_USER_NAME:-Owner}" --email="$FIRST_USER_EMAIL" --password="$FIRST_USER_PASSWORD" --no-interaction
SH
chmod 755 /etc/entrypoint.d/60-first-user.sh
exec docker-php-serversideup-entrypoint /init
 | Start script. Prepares the volume, creates the first user, and runs the workers, the scheduler and live updates beside the web server. |
| `SESSION_DRIVER` | Relaticle | redis | Where sign-in sessions are stored. |
| `AUTORUN_ENABLED` | Relaticle | true | Runs the startup tasks, such as migrations and caches. |
| `TRUSTED_PROXIES` | Relaticle | * | Accepts the HTTPS headers from Railway's proxy. Without it, page links use http. |
| `FIRST_USER_EMAIL` | Relaticle | - | Your email address. You sign in with it. |
| `QUEUE_CONNECTION` | Relaticle | redis | Where background jobs wait. |
| `MAIL_FROM_ADDRESS` | Relaticle | hello@example.com | Sender address for outgoing email. |
| `REVERB_APP_SECRET` | Relaticle | (secret) | Signs live updates. Generated for you. |
| `FIRST_USER_PASSWORD` | Relaticle | (secret) | Your first password. Generated for you. Copy it from the Variables tab, sign in, then change it under Settings, Security. |
| `BROADCAST_CONNECTION` | Relaticle | reverb | Live updates, through the Reverb server in this container. |
| `BROADCAST_REVERB_HOST` | Relaticle | 127.0.0.1 | Reverb runs in this container. |
| `BROADCAST_REVERB_PORT` | Relaticle | 8081 | Reverb port inside the container. |
| `SESSION_SECURE_COOKIE` | Relaticle | true | Sends the session cookie over HTTPS only. |
| `PHP_OPCACHE_ENABLE_CLI` | Relaticle | 0 | Off, so the background workers use less memory. |
| `RELATICLE_UPDATE_CHECK` | Relaticle | false | true checks relaticle.com for new versions once a day. |
| `BROADCAST_REVERB_SCHEME` | Relaticle | http | Traffic inside the container. Browsers still use HTTPS. |
| `AUTORUN_LARAVEL_MIGRATION` | Relaticle | true | Updates the database at each start. |
| `REQUIRE_EMAIL_VERIFICATION` | Relaticle | true | Keep true on a public address. New users must confirm their email before they get in. |
| `AUTORUN_LARAVEL_MIGRATION_TIMEOUT` | Relaticle | 120 | Seconds to wait for Postgres on startup. |
| `AUTORUN_LARAVEL_MIGRATION_ISOLATION` | Relaticle | true | Lets only one container update the database at a time. |
| `RELATICLE_FEATURE_SETUP_CONVERSATION` | Relaticle | false | Guided setup by the AI assistant. Set true after you add an AI key. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for you. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec 'exec /bin/sh -ec "$RELATICLE_BOOT"'`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage`
- **Start command:** `/bin/sh -ec 'exec docker-entrypoint.sh redis-server --appendonly yes --requirepass "$REDIS_PASSWORD"'`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/relaticle-2)
