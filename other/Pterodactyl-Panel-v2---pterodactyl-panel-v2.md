# Deploy Pterodactyl Panel v2 on Railway

Pterodactyl Panel v2 game server panel with MariaDB + Redis, zero config

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pterodactyl-panel-v2)

## About

This template deploys **Pterodactyl Panel v2.0.0** with MariaDB and Redis already connected. There are no variables to fill in. Database tables are created automatically on boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:7.4-alpine` | Database |
| Pterodactyl Panel v2 | `ghcr.io/pterodactyl/panel:v2.0.0` | Web service |
| MariaDB | `mariadb:11.4` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | Redis | (secret) |
| `DB_PASSWORD` | Pterodactyl Panel v2 | (secret) |
| `REDIS_PASSWORD` | Pterodactyl Panel v2 | (secret) |
| `MARIADB_PASSWORD` | MariaDB | (secret) |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --appendonly yes --requirepass "$REDIS_PASSWORD"'`
- **Volume:** `/data`
- **Start command:** `/bin/ash -c 'cd /app; : "${APP_TIMEZONE:=UTC}" "${APP_ENVIRONMENT_ONLY:=false}" "${TRUSTED_PROXIES:=*}" "${CACHE_STORE:=redis}" "${SESSION_DRIVER:=redis}" "${SESSION_CONNECTION:=sessions}" "${QUEUE_CONNECTION:=redis}" "${REDIS_QUEUE_RETRY_AFTER:=90}" "${MAIL_MAILER:=log}" "${MAIL_FROM_ADDRESS:=noreply@example.com}" "${APP_SERVICE_AUTHOR:=noreply@example.com}" "${PTERODACTYL_TELEMETRY_ENABLED:=false}"; export APP_TIMEZONE APP_ENVIRONMENT_ONLY TRUSTED_PROXIES CACHE_STORE SESSION_DRIVER SESSION_CONNECTION QUEUE_CONNECTION REDIS_QUEUE_RETRY_AFTER MAIL_MAILER MAIL_FROM_ADDRESS APP_SERVICE_AUTHOR PTERODACTYL_TELEMETRY_ENABLED; mkdir -p /etc/my.cnf.d; printf "[client]\nssl-verify-server-cert=0\n" | tee /etc/my.cnf.d/zz-railway.cnf > /root/.my.cnf; n=0; until php artisan migrate --force --no-interaction; do n=$((n+1)); if [ "$n" -ge 30 ]; then echo "Migrations failed after 30 attempts" >&2; exit 1; fi; echo "Waiting for database ($n/30)..."; sleep 5; done; exec /bin/ash /app/.github/docker/entrypoint.sh supervisord -n -c /etc/supervisord.conf'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/var`
- **Start command:** `/bin/sh -c 'export MARIADB_DATABASE="${MARIADB_DATABASE:-panel}" MARIADB_USER="${MARIADB_USER:-pterodactyl}"; exec docker-entrypoint.sh mariadbd'`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pterodactyl-panel-v2)
