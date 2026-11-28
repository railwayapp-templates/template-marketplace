# Deploy Mautic 7.2 Marketing Automation (MySQL, Cron, Workers) on Railway

Open-source marketing automation: email campaigns, segments, landing pages.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mautic-72-marketing-automation-mysql-cro)

## About

Mautic is the open-source marketing automation platform: contacts and segments, email campaigns and newsletters, multi-step campaign workflows, landing pages, forms, lead scoring and website tracking. This template runs Mautic 7 on Railway with MySQL, its cron jobs and queue workers, installed from the command line so the web installer is never exposed.

Mautic is a Symfony (PHP) application. Besides the web server it needs scheduled jobs (segment and campaign updates, segment emails, imports, webhooks, reports) and queue workers that send queued emails and process tracking hits. All of them read the same configuration file and media folders, and a fresh install serves a web installer that anyone who finds the URL could complete. This community template pins the official 7.2.2 Apache image and runs Apache, a cron scheduler and the messenger workers under supervisord in one service, because they share files and a Railway volume belongs to one service. Mautic is installed with the CLI from your variables before Apache starts, data lives on a volume at `/data`, and HTTP API mail transports are added for plans without SMTP.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.4.13@sha256:8c233bad33d520a7aae1c1e619c3a9775f4a1ba2d463d692fada04ec7f40be00` | Database |
| Mautic | [baranberkay96/mautic-railway](https://github.com/baranberkay96/mautic-railway) (branch: main) (root: /services/mautic) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Private hostname of this database. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | - | User for Mautic and Railway's Data tab. |
| `MYSQL_URL` | MySQL | - | Private connection URL. |
| `MYSQL_USER` | MySQL | (secret) | User created on the first start with all rights on MYSQL_DATABASE. |
| `MYSQLDATABASE` | MySQL | - | Database for Mautic and Railway's Data tab. |
| `MYSQLPASSWORD` | MySQL | (secret) | Password for Mautic and Railway's Data tab. |
| `MYSQL_DATABASE` | MySQL | mautic | Database created on the first start. |
| `MYSQL_PASSWORD` | MySQL | (secret) | Password of MYSQL_USER (generated). |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password (generated). |
| `PORT` | Mautic | 80 | Port Apache listens on; the public domain points here. |
| `MAUTIC_DB_HOST` | Mautic | - | MySQL host (private network). |
| `MAUTIC_DB_NAME` | Mautic | - | MySQL database. |
| `MAUTIC_DB_PORT` | Mautic | - | MySQL port. |
| `MAUTIC_DB_USER` | Mautic | (secret) | MySQL user. |
| `MAUTIC_SITE_URL` | Mautic | - | Public URL used in tracking scripts and email links. Change it with a custom domain. |
| `MAUTIC_ADMIN_EMAIL` | Mautic | - | Email of the admin user created on the first start. |
| `MAUTIC_DB_DATABASE` | Mautic | - | Same database name (read by the official image's scripts). |
| `MAUTIC_DB_PASSWORD` | Mautic | (secret) | MySQL password. |
| `MAUTIC_ADMIN_PASSWORD` | Mautic | (secret) | Admin password (12-72 chars), applied at every start: change it here, not in the app. |
| `MAUTIC_ADMIN_USERNAME` | Mautic | (secret) | Admin login name. |
| `MAUTIC_TRUSTED_PROXIES` | Mautic | ["0.0.0.0/0","::/0"] | Proxies whose X-Forwarded-* headers Mautic trusts (JSON list); Railway's edge needs all. |
| `MAUTIC_MESSENGER_DSN_HIT` | Mautic | doctrine://default | Queue page and email hits in the database; the built-in workers process them. |
| `MAUTIC_MESSENGER_DSN_EMAIL` | Mautic | doctrine://default | Queue emails in the database; the built-in workers send them. |
| `PHP_INI_VALUE_MEMORY_LIMIT` | Mautic | 512M | PHP memory limit per process. |
| `PHP_INI_VALUE_DATE_TIMEZONE` | Mautic | UTC | PHP time zone. |
| `DOCKER_MAUTIC_WORKERS_CONSUME_HIT` | Mautic | 1 | Hit queue workers (1-9). |
| `DOCKER_MAUTIC_WORKERS_CONSUME_EMAIL` | Mautic | 1 | Email queue workers (1-9). |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=256M`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/railway-healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Tags:** mautic, marketing-automation, email-marketing, campaigns, crm · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/mautic-72-marketing-automation-mysql-cro)
