# Deploy Louez | (Just Updated) Equipment Rental Platform, Admin Login Generated, Sign-Up Closed on Railway

Louez self-hosted equipment rental platform, online booking, MySQL, MinIO

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/louez-or-just-updated-equipment-rental-p)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner login, the session secret and the database and storage passwords are generated, the server cannot start without them, and the owner account exists before the first request. Louez is a self-hosted equipment rental platform: an online storefront with booking and availability, and a dashboard for the owner with the catalogue, reservations, rental contracts, payments, a calendar and customer email.

This template runs three services: **louez**, the upstream Louez image (v2.3.1) pinned by digest through a thin wrapper, **mysql**, a MySQL 8.4 database with a volume at `/var/lib/mysql` that holds the catalogue, reservations and accounts, and **minio**, a private S3 storage service with a volume at `/data` that holds uploaded product photos and documents. Louez keeps nothing on its own disk, so the `louez` service has no volume. One public domain serves the storefront, the dashboard and the API, and product images are served from the same domain under `/files`. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /api/health`.

**What the wrapper fixes.** Upstream has no first account until someone registers in a browser, and the first registration becomes the owner: whoever reaches a fresh deploy first owns it. Every setting (database address, storage endpoint and keys, the app URLs and the session secret) is also something to type. The wrapper bakes the fixed settings into the image so the deploy form is empty, starts the server on a loopback port, registers the owner from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, which closes public registration, and only then starts the real server on `PORT`, so the open sign-up page is never reachable from outside. It refuses to start without a strong admin password and session secret, and a restart leaves the existing account unchanged. Read from the upstream source and checked on a Railway deploy: sign-up from outside answers 403, the generated login signs in. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain, sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`, create your store and add equipment to the catalogue. Everything is stored in MySQL and MinIO on volumes, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `louez` service)
- Private URL: `http://louez.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `louez` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain)
- Auth: `POST /api/auth/sign-in/email` with `{"email","password"}` and an `Origin` header equal to the public URL sets a session cookie; send the cookie back on later calls. A wrong password answers `401`; a write without the cookie answers `401`.
- Health: `GET /api/health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| minio | `pgsty/minio@sha256:b6bfe7239bfc83fb90d31612d9704d86039dd714f7904b3f1ad68f211e602372` | Database |
| mysql | `mysql:8.4@sha256:a81d043930e51745522bd5c430961cf8286f0a23f0a9a2a6e0108f7ea71b0902` | Database |
| louez | `ghcr.io/bon5co/louez-railway:2.3.1@sha256:dbbbc6217a0ae73f1608aaa54b19dfa9e9d0466e3482caeeffbad782681f1de0` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |
| `MYSQL_ROOT_PASSWORD` | mysql | (secret) |
| `AUTH_SECRET` | louez | (secret) |
| `ADMIN_PASSWORD` | louez | (secret) |
| `S3_SECRET_ACCESS_KEY` | louez | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /data/louez && echo "[railway] uid=$(id -u) owner=$(stat -c %u:%g /data)" && exec /usr/bin/docker-entrypoint.sh minio server /data --address ":9000" --console-address ":9001"'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'export MYSQL_DATABASE=louez; MEM=$(cat /sys/fs/cgroup/memory.max 2>/dev/null || echo max); case "$MEM" in ""|max|*[!0-9]*) MEM=2147483648;; esac; BP=$((MEM / 1024 / 1024 * 50 / 100)); [ "$BP" -lt 128 ] && BP=128; echo "[railway] innodb_buffer_pool_size=${BP}M"; exec docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=${BP}M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/louez-or-just-updated-equipment-rental-p)
