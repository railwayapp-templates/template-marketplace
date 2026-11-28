# Deploy Mixpost | (Just Updated) Self-Hosted Social Media Scheduler, No License Key, Admin Password Generated on Railway

Mixpost self-hosted social media scheduler, Buffer alternative, no license

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mixpost-or-just-updated-self-hosted-soci)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill and no license key: the owner password and app key are generated, MariaDB and Redis come with the template, and everything sits on volumes. Mixpost is a self-hosted social media management and scheduling app: plan, schedule and publish posts to Facebook, Instagram, X, LinkedIn, Mastodon and more from one calendar, a free alternative to Buffer and Hootsuite.

This template runs three services: **mixpost**, the upstream Mixpost Lite v2.6.0 image (MIT, pinned by digest) through a thin wrapper, with a volume at `/var/www/html/storage/app` for uploaded media; **mariadb**, MariaDB 11.8 with a volume at `/var/lib/mysql`; and **redis**, Redis 8 with a volume at `/data`, which carries the queue that Horizon works through when posts publish. One public domain serves the app. The listener is on Railway's injected `PORT`, and the healthcheck is `GET /mixpost/login`.

**What the wrapper fixes.** Upstream's start script creates a default administrator, `admin@example.com` with the password `changeme`, on every fresh database, so a new instance is open to anyone who tries the default login. The wrapper replaces that step with an owner created from the `ADMIN_PASSWORD` variable, and re-syncs the password on every boot, so the default account never exists. It also waits for MariaDB before migrating, makes nginx listen on Railway's port over IPv4 and IPv6, and trusts Railway's proxy so links and cookies are HTTPS. The paid Mixpost Pro and Enterprise images need a `LICENSE_KEY`; this template runs the free Lite edition and asks for nothing.

**Using it.** Open the domain, go to `/mixpost` and log in with `admin@mixpost.example` and the value of `ADMIN_PASSWORD`. To use another email, add an `ADMIN_EMAIL` variable to the mixpost service. Connect your social accounts under Services, then create posts. Lite has no REST API: an agent works through the same session login as the browser, with the XSRF cookie, as the script below does. Keep the three volumes: they are the whole instance.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `mixpost` service); the app is under `/mixpost`
- Private URL: `http://mixpost.railway.internal:8080` (IPv4 and IPv6)
- Credentials: the variable `ADMIN_PASSWORD` on the `mixpost` service is the owner password; the owner email is `admin@mixpost.example` (add an `ADMIN_EMAIL` variable to change it)
- Auth: a session login. `GET /mixpost/login` sets the `XSRF-TOKEN` cookie; `POST /mixpost/login` with JSON `{"email": ..., "password": ...}` and the header `X-XSRF-TOKEN` (the URL-decoded cookie value) answers 302 and sets the session cookie. Every other write needs that session and the same header. A write with no login answers 401, a wrong password answers 422, the old default account `admin@example.com` answers 422, and there is no public registration (`/register` answers 404).
- Health: `GET /mixpost/login` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |
| redis | `redis:8.2.1-alpine` | Database |
| mixpost | `ghcr.io/bon5co/mixpost-railway:2.6.0@sha256:df1958f1fe17199405f8a9075a080884ff88d7ffaf712629e2bc64ffdfb3c186` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_PASSWORD` | mariadb | (secret) |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `DB_PASSWORD` | mixpost | (secret) |
| `ADMIN_PASSWORD` | mixpost | (secret) |
| `REDIS_PASSWORD` | mixpost | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=mixpost MARIADB_USER=mixpost; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/mixpost/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/app`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mixpost-or-just-updated-self-hosted-soci)
