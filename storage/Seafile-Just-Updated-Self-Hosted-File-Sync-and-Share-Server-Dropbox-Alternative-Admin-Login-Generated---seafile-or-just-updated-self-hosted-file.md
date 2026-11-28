# Deploy Seafile | (Just Updated) Self-Hosted File Sync and Share Server, Dropbox Alternative, Admin Login Generated on Railway

Seafile file sync and share server, Dropbox alternative, admin generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/seafile-or-just-updated-self-hosted-file)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator account is created at first boot with a generated password, nobody can register an account, and the libraries, the database and the cache live on volumes. Seafile is a self-hosted file sync and share server with libraries, desktop and mobile sync clients, a web interface and a REST API, a self-hosted alternative to Dropbox and Google Drive.

This template runs three services: **seafile** (the upstream Seafile Community Edition 14.0.9 image, pinned by digest, through a thin wrapper, with a volume at `/shared` that holds the libraries, the configuration and the logs), **mariadb** (MariaDB 10.11 with a volume, three databases created by Seafile at the first boot) and **redis** (Redis 8 as the cache, with a volume). One public domain on the `seafile` service serves the web interface, the sync protocol and the REST API at `/api2/`. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /api2/ping/`.

**What the wrapper fixes.** Upstream's container serves nginx on a hard-coded port 80, and its start script waits for that exact port before it starts the web application, so on Railway's injected `PORT` the stack never reports ready. The wrapper moves nginx and the readiness check to `PORT` on every boot, refuses to start if the administrator email or a password of at least 8 characters is missing, has upstream create that administrator from the variables on the first boot, and bakes every constant setting (database names and user, cache provider, protocol, port) into the image so the deploy form holds only generated secrets. Read from the upstream image's `/scripts/utils.py` (`wait_for_nginx()` looks for `:80 ` in `netstat`); not reproduced on a Railway control of the unwrapped image.

**Using it.** Open the domain and sign in with the email `INIT_SEAFILE_ADMIN_EMAIL` (`admin@` plus the public domain) and the password `INIT_SEAFILE_ADMIN_PASSWORD`, both on the `seafile` service. Create a library, upload files in the browser, or point the Seafile desktop and mobile clients at `https://` plus the domain. Registration is closed: only the administrator creates accounts. The login is created on the first boot only; change the password in the web interface afterwards, and redeploys keep the same account and libraries. The stack needs about 700 MiB of memory at idle.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `seafile` service)
- Private URL: `http://seafile.railway.internal:8080`
- Credentials: the variables `INIT_SEAFILE_ADMIN_EMAIL` and `INIT_SEAFILE_ADMIN_PASSWORD` on the `seafile` service are the login of the administrator
- Auth: `POST /api2/auth-token/` with the form fields `username` (the email) and `password` returns a JSON `token`; send it as the header `Authorization: Token ` followed by the token on every `/api2/` call. Without the token a write answers 403 or 401. Public sign-up is closed: `/accounts/register/` does not exist.
- Health: `GET /api2/ping/` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| seafile | `ghcr.io/bon5co/seafile-railway:14.0.9@sha256:36ca1e4cd85150f4eee9ad8c17fa06576db741caf9cc1d46b8b51ec9dfbd0eda` | Web service |
| redis | `redis:8@sha256:1f88291b4c57bdf249f02eb085a8669889b2d2954e91d4de5118a5da6b78dd53` | Database |
| mariadb | `mariadb:10.11@sha256:7d829180b5b2a9ba74f6242876ab401a0d7dd338a807e522ef92bc9698760f20` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | seafile | (secret) |
| `SEAFILE_MYSQL_DB_PASSWORD` | seafile | (secret) |
| `INIT_SEAFILE_ADMIN_PASSWORD` | seafile | (secret) |
| `INIT_SEAFILE_MYSQL_ROOT_PASSWORD` | seafile | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |

## Configuration

- **Healthcheck:** `/api2/ping/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/shared`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/seafile-or-just-updated-self-hosted-file)
