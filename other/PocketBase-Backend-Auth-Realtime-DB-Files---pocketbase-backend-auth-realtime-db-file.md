# Deploy PocketBase Backend (Auth, Realtime DB, Files) on Railway

Open-source backend in one file: SQLite DB, auth, files and realtime API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pocketbase-backend-auth-realtime-db-file)

## About

PocketBase is an open-source backend in a single Go binary: an embedded SQLite database with realtime subscriptions, user authentication (email, OAuth2, OTP), file storage and an admin dashboard, all behind one REST API. This template runs the official release on a Railway volume with the superuser created for you.

PocketBase keeps everything in one data directory (`pb_data`): the SQLite databases, uploaded files and backups. Hosting it well means a persistent volume, a public HTTPS domain, an admin account that exists before anyone can reach the dashboard, and settings that fit a proxy in front. This community template builds the official PocketBase release (checksum-verified) on a pinned Alpine image, mounts a Railway volume at `/pb_data`, creates the superuser from generated variables before the port opens, encrypts stored SMTP/S3 secrets, and on first start sets the app URL to your Railway domain, trusts Railway's client-IP header, turns on PocketBase's rate limits and schedules a daily backup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PocketBase | [baranberkay96/pocketbase-railway](https://github.com/baranberkay96/pocketbase-railway) (branch: main) (root: /services/pocketbase) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port PocketBase listens on; the public domain points here. |
| `PB_APP_NAME` | PocketBase | Application name used in emails, set once on the first start (later: Settings). |
| `PB_ADMIN_EMAIL` | admin@example.com | Superuser login for the dashboard at /_/. Use your own email. |
| `PB_ADMIN_PASSWORD` | (secret) | Superuser password (10-71 chars), re-applied at every start: change it here, not in the UI. |
| `PB_ENCRYPTION_KEY` | - | 32 characters that encrypt stored SMTP/S3 secrets. Never change it after the first start. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/pb_data`

**Category:** Other · **Tags:** pocketbase, backend, baas, sqlite, auth · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/pocketbase-backend-auth-realtime-db-file)
