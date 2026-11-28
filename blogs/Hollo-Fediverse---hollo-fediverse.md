# Deploy Hollo Fediverse on Railway

Hollo single-user fediverse server with PostgreSQL and media on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hollo-fediverse)

## About

Hollo is a single-user microblogging server for the fediverse. You get your own handle on your own server, follow and are followed by people on Mastodon, Misskey and other ActivityPub servers, and post from any Mastodon-compatible app. One login can run several accounts.

The template runs Hollo 0.9.26 from the official image, pinned by digest, with PostgreSQL 17. Hollo's web server and federation queue run in one service, and uploaded media stays on that service's 5 GB volume, so no S3 bucket is needed. Hollo's first-run setup page would let the first visitor choose the login; the template creates the login from a generated password before the server is reachable, so the page is never open. Copy `HOLLO_LOGIN_EMAIL` and `HOLLO_LOGIN_PASSWORD` from the Hollo service's variables, sign in, and create your account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hollo | `ghcr.io/fedify-dev/hollo:0.9.26@sha256:a10dd500445f8c56c09c5d6b0021889e5edf71dc93228389147211b49b5e7bfc` | Web service |
| PostgreSQL | `postgres:17.12-alpine@sha256:f9cf3e1f0066f0eb0c48707d864f0ac5941e9ff454a072077d97a4d278d07d73` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Hollo | 3000 | Port Hollo listens on; Railway's domain and health check use it. |
| `LOG_LEVEL` | Hollo | info | Hollo log level (debug, info, warning, error). |
| `DRIVE_DISK` | Hollo | fs | Store uploaded media on the service volume (fs). |
| `SECRET_KEY` | Hollo | (secret) | Generated key that signs Hollo's sessions (at least 44 characters). Keep it stable. |
| `BEHIND_PROXY` | Hollo | true | Must stay true: Railway's edge terminates HTTPS, and Hollo builds its fediverse IDs from the forwarded scheme and host. |
| `DATABASE_URL` | Hollo | - | Private PostgreSQL connection, built from the PostgreSQL service's variables. |
| `FS_STORAGE_PATH` | Hollo | /var/lib/hollo/media | Media directory inside the Hollo volume. |
| `STORAGE_URL_BASE` | Hollo | - | Public URL of the media directory. Change it to https://YOUR_DOMAIN/assets/ if you use your own domain. |
| `HOLLO_LOGIN_EMAIL` | Hollo | (secret) | Email address you sign in with. Hollo sends no mail to it. Change it before the first deploy if you like. |
| `HOLLO_LOGIN_PASSWORD` | Hollo | (secret) | Generated password you sign in with. The template creates the login with it at first boot, so the setup page is never open to visitors. |
| `POSTGRES_DB` | PostgreSQL | hollo | Hollo database name. |
| `POSTGRES_USER` | PostgreSQL | (secret) | Hollo database user. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated database password. |

## Configuration

- **Start command:** `/bin/bash -ec "printf %s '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' | base64 -d | gzip -dc >/tmp/hollo-start.sh; exec /bin/bash /tmp/hollo-start.sh"`
- **Healthcheck:** `/nodeinfo/2.1`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/hollo`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Blogs

[View on Railway →](https://railway.com/deploy/hollo-fediverse)
