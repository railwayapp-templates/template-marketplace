# Deploy YOURLS | (Just Updated) Self-Hosted URL Shortener, Bit.ly Alternative With REST API, Admin Login Generated on Railway

YOURLS URL shortener with click stats and REST API, MariaDB included

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yourls-or-just-updated-self-hosted-url-s)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the cookie key and the database password are generated, the server cannot start without a strong login, and the database tables are created at boot. YOURLS (Your Own URL Shortener) is a self-hosted URL shortener with a web admin, click statistics, custom keywords, bookmarklets and a REST API, an open-source alternative to Bitly and TinyURL on your own domain.

This template runs two services: **yourls**, the upstream YOURLS image, pinned by digest, through a thin wrapper, and **mariadb**, a MariaDB 11.8 database with a volume at `/var/lib/mysql`. All YOURLS data (links, click logs, options) lives in MariaDB, so the application service needs no volume. One public domain serves the redirects at `/KEYWORD`, the admin at `/admin` and the API at `/yourls-api.php`. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /healthz`.

**What the wrapper fixes.** Upstream's Apache listens on a fixed 8080 instead of Railway's injected `PORT`, takes its admin login from `YOURLS_USER` and `YOURLS_PASS` with no minimum length, falls back to a random cookie key at every start (so every redeploy signs everyone out), and leaves the database tables for a human to create on `/admin/install.php`, which any visitor can do first. The wrapper refuses to start without a login password of at least 12 characters and a fixed cookie key, listens on `PORT`, creates the tables at boot and serves `/healthz`. Railway also brings back an Apache MPM that upstream removed in a later layer and Apache then refuses to start with `AH00534: More than one MPM loaded`; the wrapper disables it at boot. This was measured on a Railway deploy of the first wrapper build, whose deployment failed its healthcheck with that error until the fix. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain, go to `/admin` and sign in as `admin` with `YOURLS_PASS`. Create short links in the admin, or through the API with the same login. The login name is `admin` unless you add a `YOURLS_USER` variable. Redeploys keep the same login, the same cookie key and every link, because the data is in MariaDB on its volume.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `yourls` service)
- Private URL: `http://yourls.railway.internal:8080`
- Credentials: the variable `YOURLS_PASS` on the `yourls` service is the admin password, given as plain text; the login name is `admin` (add a `YOURLS_USER` variable to change it)
- Auth: send `username` and `password` as form fields on every call to `POST /yourls-api.php` (`action=shorturl`, `action=stats`, `action=expand`, `action=url-stats`), with `format=json`. Without them the API answers 403. There is no account registration.
- Health: `GET /healthz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `mariadb:11.8@sha256:6422478cb8e159f080fb1d8ccf65101e26fe51385787fde7d16c3b165a331f15` | Database |
| yourls | `ghcr.io/bon5co/yourls-railway:1.10.6@sha256:48b7a95ef9f7ca204d06f1dcf42b122113c519cb17174d0c843dfc5545868b94` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MARIADB_PASSWORD` | (secret) |
| `MARIADB_ROOT_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; M=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); if [ "$M" != max ]; then B=$((M / 2 / 1048576)); [ "$B" -lt 128 ] && B=128; else B=512; fi; export MARIADB_DATABASE=yourls MARIADB_USER=yourls; echo "[railway] uid=$(id -u) innodbBufferPoolMB=$B owner=$(stat -c %u:%g /var/lib/mysql)"; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=${B}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/yourls-or-just-updated-self-hosted-url-s)
