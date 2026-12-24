# Deploy Pterodactyl Panel 2.0 [Updated Dec '26] (Game Server Panel) on Railway

Game server control panel (Pterodactyl 2.0): auto admin setup, MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pterodactyl-panel-1)

## About

Pterodactyl is the open-source game server management panel: create and manage Minecraft, Rust, ARK, Valheim, CS2, Hytale and other game servers from one web UI, with users, sub-users, backups, schedules and an API. Game servers run on a separate machine with the Wings daemon; this template hosts the Panel.

This template runs the official Pterodactyl **Panel v2.0.0** image (first stable 2.0 release), **pinned by digest**, with MariaDB 11.8 and Redis 8. Database migrations and an admin account are created automatically on first boot, and the queue worker and scheduler run inside the Panel service, so nothing needs a shell. No Bitnami images (their free images were withdrawn). Email works on Railway Hobby through Postmark, Mailgun or Amazon SES over HTTPS (SMTP is blocked on Hobby). The whole stack idles at about 250 MB RAM.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Pterodactyl Panel | `ghcr.io/pterodactyl/panel:v2.0.0@sha256:f10a5fe30ff099dc3f74e46e6e1bb462bba6d2c2d5f3c60898684e7fbc67790f` | Web service |
| Redis | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | Database |
| MariaDB | `mariadb:11.8.10@sha256:2b25eed044d8a905fc485627cd479a424b44561ae5f5a39b63cc3e89edbb20d8` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_PASSWORD` | Pterodactyl Panel | (secret) |
| `ADMIN_PASSWORD` | Pterodactyl Panel | (secret) |
| `REDIS_PASSWORD` | Pterodactyl Panel | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `MARIADB_PASSWORD` | MariaDB | (secret) |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) |

## Configuration

- **Start command:** `/bin/ash -c 'export APP_URL="${APP_URL:-http://localhost}" APP_TIMEZONE="${APP_TIMEZONE:-UTC}" APP_SERVICE_AUTHOR="${APP_SERVICE_AUTHOR:-noreply@example.com}" DB_PORT="${DB_PORT:-3306}" DB_DATABASE="${DB_DATABASE:-panel}" DB_USERNAME="${DB_USERNAME:-pterodactyl}" REDIS_PORT="${REDIS_PORT:-6379}" CACHE_STORE="${CACHE_STORE:-redis}" SESSION_DRIVER="${SESSION_DRIVER:-redis}" SESSION_CONNECTION="${SESSION_CONNECTION:-sessions}" QUEUE_CONNECTION="${QUEUE_CONNECTION:-redis}" REDIS_QUEUE_RETRY_AFTER="${REDIS_QUEUE_RETRY_AFTER:-90}" TRUSTED_PROXIES="${TRUSTED_PROXIES:-*}" MAIL_MAILER="${MAIL_MAILER:-log}" MAIL_FROM_ADDRESS="${MAIL_FROM_ADDRESS:-noreply@example.com}" MAIL_FROM_NAME="${MAIL_FROM_NAME:-Pterodactyl}" QUEUE_WORKER_ENABLED="${QUEUE_WORKER_ENABLED:-true}" SCHEDULER_ENABLED="${SCHEDULER_ENABLED:-true}"; E=/app/.github/docker/entrypoint.sh; i=0; until /bin/ash $E php artisan migrate --seed --force --isolated=1 --no-interaction; do i=$((i+1)); if [ $i -ge 30 ]; then echo "migrations failed (database not reachable?)"; exit 1; fi; echo "waiting for database..."; sleep 4; done; /bin/ash $E php artisan p:user:make --email="${ADMIN_EMAIL:-admin@example.com}" --username="${ADMIN_USERNAME:-admin}" --name-first=Admin --name-last=User --password="$ADMIN_PASSWORD" --admin=1 --no-interaction >/dev/null 2>&1 && echo "Admin user created: ${ADMIN_USERNAME:-admin}"; exec /bin/ash $E supervisord -n -c /etc/supervisord.conf'`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "chown -R redis:redis /data 2>/dev/null; exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\" --appendonly yes"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "export MARIADB_DATABASE=${MARIADB_DATABASE:-panel} MARIADB_USER=${MARIADB_USER:-pterodactyl}; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --skip-name-resolve"`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pterodactyl-panel-1)
