# Deploy PriceBuddy on Railway

Self-hosted price tracker with history, alerts and a headless scraper

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pricebuddy)

## About

PriceBuddy is an open source, self-hosted price tracker. Paste a product URL from almost any store and it checks the page on a schedule, keeps the price history, compares listings across retailers and notifies you when a price or stock status moves in your favour.

This template runs the official `jez500/pricebuddy` image (Laravel, Filament, Apache) with a MySQL database and the companion `jez500/seleniumbase-scrapper` service, which renders pages in headless Chrome for stores that need a real browser. The scraper has no public domain and is reached over Railway's private network. The app's `storage` folder lives on a volume, and the built-in scheduler and queue worker run in the app container, so price checks keep running without extra services.

On first boot the database is migrated, default stores are created and an admin user is seeded from `APP_USER_EMAIL` with a generated password. Open the app, sign in with that email and the `APP_USER_PASSWORD` value from the PriceBuddy service's Variables tab, then change the password under your profile.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| scraper | `jez500/seleniumbase-scrapper:latest` | Worker |
| MySQL | `mysql:8` | Database |
| PriceBuddy | `jez500/pricebuddy:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `API_HOST` | scraper | :: | Bind address for the scraper API. Set to :: so IPv6 private networking works. |
| `API_PORT` | scraper | 3000 | Port the scraper API listens on. PriceBuddy calls it at this port over private networking. |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL, generated per deployment. |
| `PORT` | PriceBuddy | 80 | HTTP port the Apache server listens on. Must match the public domain port. |
| `APP_ENV` | PriceBuddy | production | Laravel environment. Keep as production. |
| `APP_KEY` | PriceBuddy | - | Laravel encryption key. Generated per deployment; do not change after first use or stored data becomes unreadable. |
| `APP_URL` | PriceBuddy | - | Public URL of the app, built from the Railway domain. |
| `DB_HOST` | PriceBuddy | - | MySQL host, referenced from the MySQL service over private networking. |
| `DB_PORT` | PriceBuddy | - | MySQL port, referenced from the MySQL service. |
| `APP_NAME` | PriceBuddy | PriceBuddy | Application name shown in the UI and emails. |
| `APP_DEBUG` | PriceBuddy | false | Laravel debug mode. Keep false in production so errors are not exposed. |
| `DB_DATABASE` | PriceBuddy | - | MySQL database name, referenced from the MySQL service. |
| `DB_PASSWORD` | PriceBuddy | (secret) | MySQL password, referenced from the MySQL service. |
| `DB_USERNAME` | PriceBuddy | (secret) | MySQL username, referenced from the MySQL service. |
| `APP_TIMEZONE` | PriceBuddy | UTC | Timezone used for schedules and timestamps. |
| `DB_CONNECTION` | PriceBuddy | mysql | Database driver. PriceBuddy uses MySQL in this template. |
| `APP_USER_EMAIL` | PriceBuddy | admin@example.com | Email of the admin user created on first boot. This is the sign-in email; change it before deploying. |
| `SCRAPER_BASE_URL` | PriceBuddy | - | Internal URL of the scraper API over Railway private networking. |
| `AFFILIATE_ENABLED` | PriceBuddy | true | Adds the project's affiliate tag to supported Amazon links to fund development. Set to false to disable. |
| `APP_USER_PASSWORD` | PriceBuddy | (secret) | Generated admin password, only used on first boot to seed the admin user. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/bash -c "a2dismod -f mpm_event mpm_worker >/dev/null 2>&1; a2enmod mpm_prefork >/dev/null; sed -i '/^printenv/d' /start-app.sh && exec /start-app.sh"`
- **Healthcheck:** `/admin/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pricebuddy)
