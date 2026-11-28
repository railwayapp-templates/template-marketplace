# Deploy Tipoff on Railway

A free Discord report bot that turns member reports into moderator cases.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tipoff)

## About

Tipoff is a free Discord report bot. Members report a message or a member in two clicks (right-click › Apps › Tipoff), and every report becomes a case your moderators can claim, resolve and act on without leaving Discord. Reports about the same thing join one case, and the evidence is kept even if the message is deleted.

**You probably don't need to run your own:** the official Tipoff is free and already hosted for you at https://pigeonstudios.co.uk/apps/tipoff/. This template is for running your own copy.

Tipoff is a single Node.js process with a MySQL or MariaDB database. This template runs the released Docker image (`ghcr.io/pigeon-studios-uk/tipoff:2`, which follows every 2.x release) next to a Railway MySQL database, and connects the two over Railway's private network. You only provide your own Discord application's bot token and application ID. Tipoff creates its tables on first start, waits for the database if it's still starting, and answers Railway's health check on `/health`. It needs no public domain: it only talks out to Discord. Updates arrive when you redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8` | Database |
| Tipoff | `ghcr.io/pigeon-studios-uk/tipoff:2` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB. |
| `MYSQL_DB` | Tipoff | - | The database name, filled in from the MySQL service. Leave as is. |
| `TERMS_URL` | Tipoff | - | Optional. Your bot's terms, shown in /help. |
| `MYSQL_HOST` | Tipoff | - | The database's private hostname, filled in from the MySQL service. Leave as is. |
| `MYSQL_PASS` | Tipoff | - | The database password, filled in from the MySQL service. Leave as is. |
| `MYSQL_PORT` | Tipoff | - | The database port, filled in from the MySQL service. Leave as is. |
| `MYSQL_USER` | Tipoff | (secret) | The database user, filled in from the MySQL service. Leave as is. |
| `PRIVACY_URL` | Tipoff | - | Optional. Your bot's privacy policy, shown in /help and /privacy. Your copy handles reported messages, so you need one. |
| `SUPPORT_URL` | Tipoff | - | Optional. Where your members get help with your bot, such as a Discord invite. |
| `DISCORD_TOKEN` | Tipoff | (secret) | Your bot's token: Discord Developer Portal > your application > Bot > Reset Token. Keep it secret. |
| `DISCORD_CLIENT_ID` | Tipoff | - | Your application's ID: Discord Developer Portal > General Information > Application ID. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/health`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/tipoff)
