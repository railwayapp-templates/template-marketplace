# Deploy Etherpad on Railway

Etherpad — real-time collaborative editor with authorship history

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/etherpad-3)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/etherpad-3?utm_campaign=etherpad)

![Etherpad editor](https://raw.githubusercontent.com/INAPP-Mobile/etherpad/main/assets/etherpad-editor.png)

Etherpad is the real-time collaborative editor where authorship is the default — every keystroke attributed in colour, every revision preserved, a timeslider over the full history. One click deploys it with PostgreSQL storage and a generated admin password.

This template wraps the official upstream image (`etherpad/etherpad` v3.3.24), pinned by digest, with a PostgreSQL 16 companion — the same shape as upstream's own docker-compose, instead of the default file database.

What gets deployed:

- **Etherpad** — the app service, image pinned by digest, volume for admin-installed plugins
- **PostgreSQL 16** — companion service with its own volume (pads, authors, revisions)
- **One generated form field** — the admin password (`ADMIN_PASSWORD`); database wiring is automatic
- **Boot-derived wiring** — public URL and the built-in OIDC issuer are derived from `RAILWAY_PUBLIC_DOMAIN` on every boot, so admin login works behind Railway's TLS edge

Open the public URL and create a pad. Pads are public-by-link by default and recent pads are not listed on the homepage; the admin UI is at `/admin` (username `admin`). Set `REQUIRE_AUTHENTICATION=true` plus `USER_PASSWORD` for a private instance.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| etherpad | [INAPP-Mobile/etherpad](https://github.com/INAPP-Mobile/etherpad) | Web service |
| postgres | [INAPP-Mobile/etherpad](https://github.com/INAPP-Mobile/etherpad) (root: postgres) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ADMIN_PASSWORD` | etherpad | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/etherpad-lite/src/plugin_packages`
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/etherpad-3)
