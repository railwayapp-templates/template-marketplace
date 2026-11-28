# Deploy Nextcloud on Railway

Nextcloud 34 on Postgres and Redis, admin ready on boot, cron included

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextcloud-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/nextcloud-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nextcloud-server)

[Nextcloud](https://nextcloud.com/) is the open-source file sync and collaboration platform: files on every device, sharing with links and passwords, calendars, contacts, Talk video calls, and hundreds of apps on top. This template runs Nextcloud's official image on Postgres and Redis, installs it on first boot with your admin account, and runs its background jobs on cron.

The stack is three services: Nextcloud, Postgres and Redis.

- **Installed on boot.** The first boot installs Nextcloud with your admin account, so the setup wizard is never open to whoever finds the URL first.
- **Postgres, not SQLite.** Nextcloud's own docs advise against SQLite beyond testing: it locks the whole database on every write, and the desktop and mobile clients sync slowly against it.
- **Redis for locking and caching.** Transactional file locking and the memory cache run on Redis, which keeps concurrent syncs from corrupting each other.
- **Background jobs on cron.** Cleanup, previews, notifications and shares expiry run every five minutes, not only while someone has a page open.
- **Upgrades on a tag bump.** The image is pinned to Nextcloud's stable channel. A newer tag upgrades the installation on boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.10.3-alpine` | Database |
| Nextcloud | `ghcr.io/two-workspaces/nextcloud:01351a7` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | nextcloud | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |
| `PORT` | Nextcloud | 80 | Port Apache listens on - leave as is |
| `REDIS_HOST` | Nextcloud | - | Redis for file locking and caching - private network, leave as is |
| `POSTGRES_DB` | Nextcloud | - | Postgres database - leave as is |
| `POSTGRES_HOST` | Nextcloud | - | Postgres host - private network, leave as is |
| `POSTGRES_USER` | Nextcloud | (secret) | Postgres user - leave as is |
| `OVERWRITECLIURL` | Nextcloud | - | URL used in links from background jobs and emails |
| `TRUSTED_PROXIES` | Nextcloud | 100.64.0.0/10 | Railway's proxy range, so Nextcloud sees real client IPs - leave as is |
| `PHP_MEMORY_LIMIT` | Nextcloud | 512M | PHP memory limit per request |
| `PHP_UPLOAD_LIMIT` | Nextcloud | 10G | Largest single upload through the browser (the desktop and mobile apps upload in chunks) |
| `OVERWRITEPROTOCOL` | Nextcloud | https | Railway terminates TLS in front of Nextcloud - leave as is |
| `POSTGRES_PASSWORD` | Nextcloud | (secret) | Postgres password - leave as is |
| `REDIS_HOST_PASSWORD` | Nextcloud | (secret) | Redis password - leave as is |
| `NEXTCLOUD_ADMIN_USER` | Nextcloud | (secret) | Admin username, created on first boot |
| `NEXTCLOUD_ADMIN_PASSWORD` | Nextcloud | (secret) | Admin password, set on first boot only - copy it from here to log in, then change it in Nextcloud |
| `NEXTCLOUD_TRUSTED_DOMAINS` | Nextcloud | - | Domains Nextcloud answers on, set on first boot (the second is Railway's healthcheck) - add your custom domain with occ afterwards |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`
- **Healthcheck:** `/status.php`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`

**Category:** Other

[View on Railway →](https://railway.com/deploy/nextcloud-server)
