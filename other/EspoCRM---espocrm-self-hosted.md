# Deploy EspoCRM on Railway

Self-hosted EspoCRM with MySQL, live notifications and file storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/espocrm-self-hosted)

## About

![EspoCRM logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/espocrm.png)

EspoCRM is a fast, open-source CRM for managing leads, contacts, accounts, opportunities, cases, emails and calendars, with a clean interface and a flexible entity builder. This template runs the official EspoCRM image on Railway with MySQL, the background job daemon, real-time WebSocket notifications and a Railway Bucket for attachments, all ready from the first deploy. Salesforce Starter costs $25 per user per month, and EspoCRM's own cloud starts at $15 per user. Self-hosted EspoCRM has no per-user fees and runs for about $12–20/month for your whole team.

---

A production EspoCRM install needs PHP and Apache, a MySQL database with its own user, a cron-style job runner for emails, reminders and workflows, a WebSocket server for live notifications, persistent storage for customisations, and HTTPS. Upstream's docker-compose setup spreads these across several containers and shared folders, which most PaaS hosts can't do.

This template packs them into one service that behaves like a well-run single server. Apache proxies `/wss` to the WebSocket server, so notifications appear instantly. The job daemon runs continuously, so scheduled jobs and inbound email work without extra setup. The database and user are created idempotently at boot, Apache's worker count follows the container's memory, and HSTS is enabled. On Railway, you also get automatic HTTPS and attachments in managed object storage.

**Your admin password is generated.** Sign in as `admin` with `ESPOCRM_ADMIN_PASSWORD` from the espocrm service's Variables tab, then change it in your profile.

Typical cost: **~$12–20/month** on Railway for EspoCRM and MySQL, which is tuned with a 1 GB buffer pool for speed. Ten users on Salesforce Starter cost $250/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| espocrm | [gridalpha/espocrm-railway](https://github.com/gridalpha/espocrm-railway) | Web service |
| MySQL | `mysql:9.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | espocrm | 80 | Apache listening port |
| `ESPOCRM_SITE_URL` | espocrm | - | Public URL of the instance |
| `AWS_ACCESS_KEY_ID` | espocrm | - | Bucket access key |
| `ESPOCRM_S3_BUCKET` | espocrm | - | Attachment bucket name |
| `ESPOCRM_S3_REGION` | espocrm | - | Attachment bucket region |
| `ESPOCRM_TIME_ZONE` | espocrm | UTC | Default instance timezone |
| `ESPOCRM_S3_ENDPOINT` | espocrm | - | Attachment bucket endpoint |
| `AWS_SECRET_ACCESS_KEY` | espocrm | (secret) | Bucket secret key |
| `ESPOCRM_DATABASE_HOST` | espocrm | - | Private database hostname |
| `ESPOCRM_DATABASE_NAME` | espocrm | espocrm | Application database name |
| `ESPOCRM_DATABASE_PORT` | espocrm | 3306 | Database port |
| `ESPOCRM_DATABASE_USER` | espocrm | (secret) | Application database user |
| `ESPOCRM_ADMIN_PASSWORD` | espocrm | (secret) | First administrator password |
| `ESPOCRM_ADMIN_USERNAME` | espocrm | (secret) | First administrator username |
| `ESPOCRM_CONFIG_SITE_URL` | espocrm | - | Keeps site URL current |
| `ESPOCRM_DATABASE_PASSWORD` | espocrm | (secret) | Application database password |
| `ESPOCRM_DATABASE_PLATFORM` | espocrm | Mysql | Database driver |
| `ESPOCRM_DATABASE_ADMIN_URL` | espocrm | - | Provisions database and user at boot |
| `ESPOCRM_CONFIG_LOGGER__PATH` | espocrm | data/logs/espo.log | Application log location |
| `ESPOCRM_CONFIG_USE_WEB_SOCKET` | espocrm | true | Real-time notifications |
| `ESPOCRM_CONFIG_LOGGER__ROTATION` | espocrm | true | Rotate application logs |
| `ESPOCRM_CONFIG_LOGGER__PRINT_TRACE` | espocrm | true | Stack traces in the log |
| `MYSQLHOST` | MySQL | - | Private hostname, never publicly exposed |
| `MYSQLPORT` | MySQL | 3306 | MySQL port on the private network |
| `MYSQLUSER` | MySQL | root | Superuser; give the app a scoped user instead |
| `MYSQL_URL` | MySQL | - | Private-network connection string |
| `MYSQLDATABASE` | MySQL | - | Alias consumers reference as ${{MySQL.MYSQLDATABASE}} |
| `MYSQLPASSWORD` | MySQL | (secret) | Alias of the root password |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first init |
| `MYSQL_PUBLIC_URL` | MySQL | - | External connection string; empty host/port until a TCP proxy exists |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password, generated once at init — read only when the data dir is created |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/espocrm-self-hosted)
