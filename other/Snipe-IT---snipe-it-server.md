# Deploy Snipe-IT on Railway

IT asset management: laptops, licenses, check-outs, audits, with MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/snipe-it-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/snipe-it-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=snipe-it-server)

[Snipe-IT](https://github.com/grokability/snipe-it) is free, open-source IT asset management: who has which laptop, phone or licence, what it cost, when its warranty ends and when it was last audited. This template runs Snipe-IT 8.8.6 (the official image, pinned) with its own private MariaDB database. The database is installed and the administrator created before the site opens.

- **No setup wizard for strangers.** A fresh Snipe-IT gives the administrator account to whoever opens `/setup` first. Here the database is installed and the administrator created from the service variables before the web server starts, and `/setup` stays closed. There is no default login.
- **Two services.** Snipe-IT on Apache with PHP 8.5, and MariaDB 11.4 on the private network with no public port. Photos, uploaded files, signed acceptances, backups, sign-in sessions and the API's signing keys are on the Snipe-IT volume at `/var/lib/snipeit`; everything else is in MariaDB on its own volume.
- **Scheduled jobs included.** The image's scheduler runs the daily alerts (low stock, expiring licences and warranties, upcoming audits, overdue check-ins), the weekly backup and the cleanup of old ones.
- **A clear page instead of a crash loop.** If the volume is missing, a variable is unusable, `APP_KEY` has changed or the database refuses the credentials, the service shows a page that says what to fix and touches nothing. A first install that is cut short starts over by itself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Snipe-IT | [two-workspaces/snipe-it-server](https://github.com/two-workspaces/snipe-it-server) | Web service |
| MariaDB | `mariadb:11.4.14` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Snipe-IT | 8080 | Port Apache listens on; leave it at 8080. |
| `APP_KEY` | Snipe-IT | - | Generated encryption key for stored passwords, two-factor secrets and encrypted fields. Keep a copy and never change it. |
| `APP_URL` | Snipe-IT | - | Public HTTPS address, without a trailing slash. Change it when you add a custom domain. |
| `DB_HOST` | Snipe-IT | - | MariaDB host on the private network; leave as is. |
| `DB_PORT` | Snipe-IT | 3306 | MariaDB port; leave as is. |
| `SITE_NAME` | Snipe-IT | Snipe-IT | Site name shown in the header when the database is installed; change it under Admin, Branding later. |
| `APP_LOCALE` | Snipe-IT | en-US | Default language, like en-US, en-GB, de-DE or fr-FR. |
| `ADMIN_EMAIL` | Snipe-IT | admin@example.com | Email address of the first administrator, also used for alerts. Change it here before the first deploy, or in Snipe-IT later. |
| `DB_DATABASE` | Snipe-IT | - | Database name, wired to the bundled MariaDB; leave as is. |
| `DB_PASSWORD` | Snipe-IT | (secret) | Database password, wired to the bundled MariaDB; leave as is. |
| `DB_USERNAME` | Snipe-IT | (secret) | Database user, wired to the bundled MariaDB; leave as is. |
| `MAIL_MAILER` | Snipe-IT | log | How email is sent: log drops every message. Set smtp (Railway Pro) or microsoft-graph, with the settings in the README. |
| `APP_TIMEZONE` | Snipe-IT | UTC | Time zone for dates and scheduled alerts, like Europe/Berlin. |
| `ADMIN_PASSWORD` | Snipe-IT | (secret) | Password of the first administrator, set when the database is installed. Change it in Snipe-IT afterwards. |
| `ADMIN_USERNAME` | Snipe-IT | (secret) | Username of the first administrator, created when the database is installed. |
| `MAIL_FROM_ADDR` | Snipe-IT | snipe-it@example.com | Sender address of Snipe-IT's email. |
| `MAIL_FROM_NAME` | Snipe-IT | Snipe-IT | Sender name of Snipe-IT's email. |
| `PHP_UPLOAD_LIMIT` | Snipe-IT | 100 | Largest upload in megabytes (photos, files, CSV imports, backups to restore). |
| `MARIADB_USER` | MariaDB | (secret) | Database user for Snipe-IT. |
| `MARIADB_DATABASE` | MariaDB | snipeit | Database name. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated database password. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated database administrator password. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/snipeit`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=64M --max-connections=100 --key-buffer-size=8M --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/snipe-it-server)
