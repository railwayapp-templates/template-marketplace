# Deploy Relaticle (Official Image) on Railway

Open-source CRM, HubSpot alternative, with AI assistant and MCP server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/relaticle-official-image)

## About

Relaticle is an open-source CRM: people, companies, opportunities, tasks and notes in a fast Filament interface, with custom fields, CSV import, team workspaces, an AI assistant that works on your own records, and an MCP server so Claude or ChatGPT can read and update the CRM for you. A self-hosted alternative to HubSpot, Pipedrive and Attio.

Relaticle is a Laravel application that needs PostgreSQL, Redis, queue workers, a scheduler and a websocket server. This template deploys the official `ghcr.io/relaticle/relaticle` image pinned to v3.11.0 next to Postgres 17 and Redis, wired over Railway's private network. The web server, queue workers, scheduler and realtime server run together in the Relaticle service so uploads and imports share one volume. Database migrations run automatically on every boot.

Nothing to fill in at deploy time: the app key and the database and Redis passwords are generated for your deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17-alpine` | Database |
| Redis | `redis:8.2` | Database |
| Relaticle | `ghcr.io/relaticle/relaticle:3.11.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | relaticle | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password. |
| `PORT` | Relaticle | 8080 | Port nginx listens on; pinned so Railway's healthcheck probes it. |
| `APP_ENV` | Relaticle | production | Laravel environment. |
| `APP_KEY` | Relaticle | - | Encryption key, generated per deploy. Changing it logs everyone out and breaks encrypted data. |
| `APP_URL` | Relaticle | - | Public URL. Update it if you add a custom domain. |
| `DB_HOST` | Relaticle | - | Postgres private hostname. |
| `DB_PORT` | Relaticle | 5432 | Postgres port. |
| `APP_NAME` | Relaticle | Relaticle | Name shown in the UI and emails. |
| `APP_DEBUG` | Relaticle | false | Never true on a public URL: it leaks secrets in error pages. |
| `LOG_LEVEL` | Relaticle | warning | Log verbosity. |
| `REDIS_HOST` | Relaticle | - | Redis private hostname. |
| `REDIS_PORT` | Relaticle | 6379 | Redis port. |
| `CACHE_STORE` | Relaticle | redis | Cache shared by web and workers. |
| `DB_DATABASE` | Relaticle | - | Database name. |
| `DB_PASSWORD` | Relaticle | (secret) | Database password. |
| `DB_USERNAME` | Relaticle | (secret) | Database user. |
| `LOG_CHANNEL` | Relaticle | stderr | Logs go to Railway's log view. |
| `MAIL_MAILER` | Relaticle | log | Mail is written to the log until you configure SMTP (MAIL_MAILER=smtp plus MAIL_HOST etc). |
| `APP_TIMEZONE` | Relaticle | UTC | Server timezone. |
| `DB_CONNECTION` | Relaticle | pgsql | Database driver. |
| `TRUSTED_HOSTS` | Relaticle | healthcheck.railway.app,localhost,127.0.0.1 | Extra hostnames accepted besides APP_URL: Railway's healthchecker and the in-container worker probe. |
| `OPENAI_API_KEY` | Relaticle | (secret) | Optional. Enables the AI assistant with OpenAI models. |
| `REDIS_PASSWORD` | Relaticle | (secret) | Redis password. |
| `RELATICLE_BOOT` | Relaticle | set -e
# Railway volumes mount root-owned; the app runs as www-data.
mkdir -p /var/www/html/storage/app/public /var/www/html/storage/app/private
chown -R www-data:www-data /var/www/html/storage/app
# Passport (OAuth for the REST API and MCP) needs an RSA key pair and upstream leaves it to the deployer.
# Without it the api guard answers every unauthenticated request with a 500. Keep one pair on the volume
# so tokens survive redeploys; set PASSPORT_PRIVATE_KEY and PASSPORT_PUBLIC_KEY to use your own.
if [ -z "$PASSPORT_PRIVATE_KEY" ]; then
  K=/var/www/html/storage/app/private/passport
  mkdir -p $K
  [ -s $K/oauth-private.key ] && [ -s $K/oauth-public.key ] || php -r '$k=openssl_pkey_new(["private_key_bits"=>4096,"private_key_type"=>OPENSSL_KEYTYPE_RSA]); openssl_pkey_export($k,$p); file_put_contents($argv[1],$p); file_put_contents($argv[2],openssl_pkey_get_details($k)["key"]);' $K/oauth-private.key $K/oauth-public.key
  chown -R www-data:www-data $K && chmod 700 $K && chmod 600 $K/oauth-private.key $K/oauth-public.key
  ln -sf $K/oauth-private.key /var/www/html/storage/oauth-private.key
  ln -sf $K/oauth-public.key /var/www/html/storage/oauth-public.key
fi
# Upstream proxies /reverb to a separate reverb:8080 via Docker's DNS; here Reverb runs in this container.
cat > /etc/nginx/server-opts.d/reverb.conf <<'NGINX'
location /reverb/app/ {
    rewrite ^/reverb(/.*)$ $1 break;
    proxy_pass http://127.0.0.1:8081;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
}
NGINX
keep() { while :; do runuser -u www-data -- php /var/www/html/artisan "$@" || true; echo "artisan $1 exited, restarting in 5s"; sleep 5; done; }
# Three plain queue workers instead of Horizon: upstream's production Horizon profile pins 12+ idle
# workers (~2 GB) with no env knob for the email ones. Timeouts mirror config/horizon.php and stay
# under each connection's retry_after (360s redis, 150s redis-chat).
# Workers start once the web side is up, i.e. after the entrypoint has migrated and cached config.
(until curl -sf -o /dev/null http://127.0.0.1:8080/up; do sleep 3; done
 keep queue:work redis --queue=imports,default --timeout=300 --tries=1 &
 keep queue:work redis --queue=emails-priority,emails-sync,emails-import,emails-bulk --timeout=330 --tries=3 &
 keep queue:work redis-chat --queue=chat --timeout=130 --tries=1 &
 keep schedule:work & keep reverb:start --host=127.0.0.1 --port=8081 & wait) &
exec docker-php-serversideup-entrypoint /init
 | Container boot script: fixes volume ownership, creates the OAuth key pair once, runs queue workers, the scheduler and Reverb beside the web server. Edit only if you know why. |
| `SESSION_DRIVER` | Relaticle | redis | Session store. |
| `TRUSTED_PROXIES` | Relaticle | * | Trust X-Forwarded-* from Railway's edge, the only way in. Without it every generated URL is http://. |
| `QUEUE_CONNECTION` | Relaticle | redis | Queue backend, processed by Horizon. |
| `ANTHROPIC_API_KEY` | Relaticle | (secret) | Optional. Enables Claude models in the AI assistant. |
| `MAIL_FROM_ADDRESS` | Relaticle | hello@example.com | Sender address for outgoing mail. |
| `BROADCAST_CONNECTION` | Relaticle | reverb | Realtime updates via the bundled Reverb server. |
| `BROADCAST_REVERB_HOST` | Relaticle | 127.0.0.1 | Reverb runs in this container. |
| `BROADCAST_REVERB_PORT` | Relaticle | 8081 | Reverb's in-container port (nginx owns 8080). |
| `BROADCAST_REVERB_SCHEME` | Relaticle | http | Loopback, no TLS. |
| `REQUIRE_EMAIL_VERIFICATION` | Relaticle | false | No mailer is configured by default, so verification mail would never arrive. Set true after adding SMTP. |
| `RELATICLE_FEATURE_SOCIAL_AUTH` | Relaticle | false | Shows 'Continue with Google' on login. Set true after adding GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET. |
| `AUTORUN_LARAVEL_MIGRATION_TIMEOUT` | Relaticle | 180 | Seconds to wait for Postgres before migrating. A fresh deploy starts both at once. |
| `RELATICLE_FEATURE_SETUP_CONVERSATION` | Relaticle | false | AI-guided setup chat after signup. Needs an AI key; set true after adding OPENAI_API_KEY or ANTHROPIC_API_KEY. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv RELATICLE_BOOT > /tmp/boot.sh && exec sh /tmp/boot.sh"`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/app`

**Category:** Other

[View on Railway →](https://railway.com/deploy/relaticle-official-image)
