# Deploy NodeBB on Railway

NodeBB — real-time forum with categories, chat, and plugins

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nodebb-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/nodebb-2?utm_campaign=nodebb)

![NodeBB forum on desktop and mobile](https://raw.githubusercontent.com/INAPP-Mobile/nodebb/main/assets/nodebb-screenshot.png)

NodeBB is modern forum software built on Node.js (15k+ GitHub stars, GPL-3.0): categories and topics with real-time notifications over websockets, built-in chat, groups, and a large plugin/theme ecosystem. This template deploys NodeBB 4.17.0 pinned by digest with a PostgreSQL companion — with no web-installer wizard: the admin account and database are wired automatically on first boot.

This template wraps the official upstream image (`ghcr.io/nodebb/nodebb` 4.17.0), pinned by digest, plus a PostgreSQL 16 companion. The stock image launches an interactive web installer on first boot and makes you type database credentials by hand; this wrapper instead runs NodeBB's automated CLI setup with generated values, re-derives the forum URL and port from your live Railway domain on every boot, and persists config, uploads, and compiled assets on one volume.

What gets deployed:

- **nodebb** — NodeBB 4.17.0, image pinned by digest, volume at `/data` (config, uploads, compiled assets)
- **postgres** — PostgreSQL 16 companion, pinned by digest, volume at `/var/lib/postgresql/data`
- **Admin account** — username `admin` with the generated `ADMIN_PASSWORD` form field; log in and configure everything in the Admin Control Panel (`/admin`)
- **No wizard** — database, URL, port, and proxy trust are wired at boot; anonymous plugin-usage submission is disabled

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nodebb | [INAPP-Mobile/nodebb](https://github.com/INAPP-Mobile/nodebb) | Web service |
| postgres | [INAPP-Mobile/nodebb](https://github.com/INAPP-Mobile/nodebb) (root: postgres) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ADMIN_PASSWORD` | nodebb | (secret) |
| `POSTGRES_PASSWORD` | nodebb | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** Dockerfile, Shell, JavaScript

[View on Railway →](https://railway.com/deploy/nodebb-2)
