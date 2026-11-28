# Deploy Cypht | (Just Updated) Self-Hosted Webmail Client, Roundcube Alternative For Many IMAP Accounts, Login Generated on Railway

Cypht self-hosted webmail client, IMAP inbox, MariaDB and Redis included

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cypht-or-just-updated-self-hosted-webmai)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password and the database and Redis passwords are generated, the server cannot start without a strong login, and the database tables are created at boot. Cypht is a self-hosted webmail client that reads many IMAP accounts (and SMTP and POP-style sources) in one combined inbox, an open-source alternative to Roundcube and SnappyMail for people who keep several mailboxes.

This template runs three services: **cypht**, the upstream Cypht image pinned by digest through a thin wrapper, **mariadb**, a MariaDB 11.8 database with a volume at `/var/lib/mysql` that holds users, settings and the mail accounts you add, and **redis**, a Redis 8 instance with a volume at `/data` that holds sessions. The `cypht` service has a volume at `/var/lib/hm3/attachments` for uploaded attachments. One public domain serves the web app. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /`.

**What the wrapper fixes.** Upstream's nginx listens on a fixed port 80 and ignores Railway's injected `PORT`, and every setting is a variable the deployer would have to type. The wrapper bakes the fixed settings into the image so the deploy form is empty, points nginx at `PORT` (IPv4 and IPv6) and refuses to start without a login password of at least 12 characters. It also sets `DISABLE_IP_CHECK=true`: Cypht ends a session when the client address changes between requests, and the Railway edge address changes per request, so without it a correct login is accepted and the session is destroyed on the next page, which shows the sign-in form again with "Invalid username or password". This was measured on a Railway deploy of the first wrapper build, where the generated login signed in 0 of 1 attempts, and after the fix 1 of 1. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain and sign in as `admin` with `AUTH_PASSWORD`. Add your IMAP and SMTP accounts under the accounts page; they are stored in MariaDB, so redeploys keep them. New Cypht logins are created only by a signed-in admin.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `cypht` service)
- Private URL: `http://cypht.railway.internal:8080`
- Credentials: the variable `AUTH_PASSWORD` on the `cypht` service is the admin password, given as plain text; the login name is `admin`
- Auth: Cypht has no REST API. Sign in like a browser: `POST /` with the form fields `username`, `password` and the `hm_page_key` printed in the sign-in form, and an `Origin` header equal to the public URL (a POST without it is treated as cross-site and ends the session). Keep the cookie jar; later calls send it back.
- Health: `GET /` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cypht | `ghcr.io/bon5co/cypht-railway:2.14.0@sha256:4502efbdc3521e48dbb562091a799828947a6482062a0aa07a1aa1cf68b01d35` | Web service |
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |
| redis | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `AUTH_PASSWORD` | cypht | (secret) |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/hm3/attachments`
- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=cypht MARIADB_USER=cypht; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --maxmemory 256mb --maxmemory-policy volatile-lru'`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/cypht-or-just-updated-self-hosted-webmai)
