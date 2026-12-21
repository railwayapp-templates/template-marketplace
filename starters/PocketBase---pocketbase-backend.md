# Deploy PocketBase on Railway

Realtime backend with a SQLite database, auth, file storage and admin UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pocketbase-backend)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/pocketbase-backend?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=pocketbase-backend)

[PocketBase](https://pocketbase.io/) is an open-source backend in a single Go binary: an embedded SQLite database with realtime subscriptions, a REST API, user authentication (password, one-time codes, OAuth2, MFA), file storage and an admin dashboard. Point your web or mobile app at it with the JavaScript or Dart SDK and skip writing a backend. This template runs PocketBase 0.43.1 with its data on a Railway volume and creates your superuser on first boot.

The stack is one service with one volume.

- **Built from the official release.** The image ([source](https://github.com/two-workspaces/pocketbase)) downloads the pinned PocketBase release from the author's release site, checks its SHA-256, and puts it in a small Alpine image. No third-party build.
- **Superuser on first boot.** A one-time migration creates the superuser from `PB_ADMIN_EMAIL` and the generated `PB_ADMIN_PASSWORD`, so the dashboard is never left open for whoever finds the URL first.
- **Real client IPs.** PocketBase is set to read the client address from Railway's `X-Real-IP` header, so request logs and the built-in rate limiter see your users rather than Railway's proxy.
- **Encrypted settings.** Stored secrets (SMTP password, S3 keys, OAuth2 client secrets) are encrypted with the generated `PB_ENCRYPTION_KEY`.
- **Everything on the volume.** The database, uploaded files and backups live in `/pb_data`, so redeploys and upgrades keep your data.
- **Tiny footprint.** PocketBase idles at about 30 MB of RAM, so it fits the Free plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PocketBase | [two-workspaces/pocketbase](https://github.com/two-workspaces/pocketbase) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8090 | Port Railway routes to - leave as is |
| `PB_APP_URL` | - | Public URL used in emails and OAuth2 redirects, set on first boot - change it later in Settings |
| `PB_ADMIN_EMAIL` | - | Email you sign in to the dashboard with - the superuser is created on first boot |
| `PB_ADMIN_PASSWORD` | (secret) | Superuser password, used on first boot only - change it later in the dashboard |
| `PB_ENCRYPTION_KEY` | - | Encrypts stored settings (SMTP, S3, OAuth2 secrets) - never change it after the first boot |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/pb_data`

**Category:** Starters · **Languages:** Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/pocketbase-backend)
