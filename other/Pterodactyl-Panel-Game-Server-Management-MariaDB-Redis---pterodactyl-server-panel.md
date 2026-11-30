# Deploy Pterodactyl Panel | Game Server Management (MariaDB + Redis) on Railway

Pterodactyl game server panel with MariaDB, Redis and a ready admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pterodactyl-server-panel)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/pterodactyl-server-panel?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=pterodactyl-server-panel)

[Pterodactyl](https://pterodactyl.io) is the open-source control panel for game servers: Minecraft (Paper, Forge, Vanilla, Bungeecord), Rust, ARK, Team Fortress 2, Garry's Mod, TeamSpeak and more, each in its own isolated container. The panel is where you and your players create servers, open the console, manage files, schedule restarts and backups, and hand out sub-user access. This template runs the official panel image, version-pinned, with MariaDB and Redis, and creates your admin account on first boot.

Pterodactyl has two parts. The **Panel** (this template) is the web app and API. **Wings** is the daemon that actually runs game servers, and it needs a Docker host of its own: a VPS or a dedicated machine. Railway hosts the panel; Wings runs on your machine and connects back to it.

Three services:

- **Panel**: the official `ghcr.io/pterodactyl/panel` image (1.15.2). On every boot it waits for the database and runs migrations; on the first boot it also creates the admin from `ADMIN_EMAIL`, `ADMIN_USERNAME` and `ADMIN_PASSWORD`. Its volume keeps the generated settings.
- **MariaDB**: users, servers, nodes and eggs, on a volume.
- **Redis**: cache, sessions and the job queue.

The panel trusts Railway's proxy, so it sees HTTPS and real client addresses, and sends its logs to Railway's log view.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12.0-alpine` | Database |
| MariaDB | `mariadb:11.8.10` | Database |
| Panel | `ghcr.io/two-workspaces/pterodactyl:96856a6` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `MARIADB_USER` | MariaDB | (secret) | User for the panel. |
| `MARIADB_DATABASE` | MariaDB | panel | Database for the panel. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Password for the panel's user. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Root password. |
| `PORT` | Panel | 80 | Port of the panel's web server. Do not change. |
| `APP_ENV` | Panel | production | Laravel environment. Do not change. |
| `APP_KEY` | Panel | - | Encrypts stored secrets such as node tokens. Never change it after the first boot. |
| `APP_URL` | Panel | - | Public address of the panel. Wings nodes call back to it. Change it to https://your-domain after adding a custom domain. |
| `DB_HOST` | Panel | - | MariaDB host on the private network. |
| `DB_PORT` | Panel | 3306 | MariaDB port. |
| `REDIS_HOST` | Panel | - | Redis host on the private network. |
| `REDIS_PORT` | Panel | 6379 | Redis port. |
| `ADMIN_EMAIL` | Panel | - | Email of the first admin account, created on first boot. You log in with it. |
| `DB_DATABASE` | Panel | - | Database name. |
| `DB_PASSWORD` | Panel | (secret) | Database password. |
| `DB_USERNAME` | Panel | (secret) | Database user. |
| `LOG_CHANNEL` | Panel | stderr | Sends the panel's logs to Railway's log view. Do not change: the default log file ends up owned by root and breaks the panel. |
| `MAIL_MAILER` | Panel | log | log writes emails to the log instead of sending them. Set up SMTP later under Admin â†’ Settings â†’ Mail. |
| `APP_TIMEZONE` | Panel | UTC | Timezone for schedules and logs, e.g. Europe/Warsaw. |
| `CACHE_DRIVER` | Panel | redis | Cache in Redis. Do not change. |
| `HASHIDS_SALT` | Panel | - | Salt for the short server ids in URLs. Never change it after the first boot. |
| `DB_CONNECTION` | Panel | mysql | Database driver. Do not change. |
| `ADMIN_PASSWORD` | Panel | (secret) | Password of the first admin account. Generated for you; change it in the panel after logging in. |
| `ADMIN_USERNAME` | Panel | (secret) | Username of the first admin account. |
| `HASHIDS_LENGTH` | Panel | 8 | Length of the short server ids. |
| `REDIS_PASSWORD` | Panel | (secret) | Redis password. |
| `SESSION_DRIVER` | Panel | redis | Sessions in Redis. Do not change. |
| `TRUSTED_PROXIES` | Panel | * | Trusts Railway's proxy, so the panel sees https and real client addresses. Do not change. |
| `QUEUE_CONNECTION` | Panel | redis | Job queue in Redis. Do not change. |
| `APP_ENVIRONMENT_ONLY` | Panel | false | false lets the admin area save settings such as mail to the database. |

## Configuration

- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/auth/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/var`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pterodactyl-server-panel)
