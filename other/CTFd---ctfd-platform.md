# Deploy CTFd on Railway

Capture The Flag platform: CTFd 3.8, MariaDB + Redis, admin ready on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ctfd-platform)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ctfd-platform?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ctfd-platform)

[CTFd](https://github.com/CTFd/CTFd) is the open-source (Apache-2.0) platform behind thousands of Capture The Flag competitions and security training courses: challenges with flags and hints, a live scoreboard, users or teams, and plugins. This template runs a pinned CTFd release on MariaDB and Redis, keeps uploaded challenge files on a volume, and creates your admin on first boot, so the setup page is never open to whoever finds the URL first.

Three services on Railway's private network:

- **CTFd**: the web app (gunicorn with gevent). Each start applies database migrations first. Challenge files are stored on a volume at `/var/uploads`.
- **MariaDB** with a volume: users, challenges, solves and settings.
- **Redis**: CTFd's cache and session store.

Everything survives redeploys. A bare CTFd container with its default SQLite database and no volume loses the whole event on the next redeploy; this one does not.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| CTFd | `ghcr.io/two-workspaces/ctfd:0a35f6b` | Web service |
| Redis | `redis:8.12.0-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | MariaDB | (secret) | Database user |
| `MARIADB_DATABASE` | MariaDB | ctfd | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | CTFd | 8000 | Port CTFd listens on - leave as is |
| `WORKERS` | CTFd | 1 | Gunicorn workers (gevent, so one handles many players). Raise with more RAM for big events |
| `CTFD_NAME` | CTFd | My CTF | Event name shown on the site, set on first boot only - change it later in Admin > Config |
| `REDIS_URL` | CTFd | - | Redis cache - private network, leave as is |
| `SECRET_KEY` | CTFd | (secret) | Signs sessions - auto-generated, keep it secret |
| `DATABASE_URL` | CTFd | - | MariaDB - private network, leave as is |
| `REVERSE_PROXY` | CTFd | true | Trust Railway's proxy for client IPs and HTTPS - leave as is |
| `UPLOAD_FOLDER` | CTFd | /var/uploads | Challenge files live on the volume here - leave as is |
| `CTFD_ADMIN_NAME` | CTFd | admin | Admin user name, created on first boot only (not an email address) |
| `CTFD_ADMIN_EMAIL` | CTFd | - | Your email - the admin account's email, created on first boot |
| `CTFD_ADMIN_PASSWORD` | CTFd | (secret) | Admin password, set on first boot only - copy it from here to log in, then change it in CTFd |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --wait_timeout=28800`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/uploads`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ctfd-platform)
