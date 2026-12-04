# Deploy Umami on Railway

Cookie-free Google Analytics alternative, admin password set on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/umami-web-analytics)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/umami-web-analytics?referralCode=sLjDXb&amp;utm_medium=integration&amp;utm_source=button&amp;utm_campaign=umami-web-analytics)

[Umami](https://umami.is/) is a simple, privacy-friendly alternative to Google Analytics. It counts page views, visitors, referrers, countries, devices and custom events without cookies and without collecting personal data, so you don't need a consent banner for it. This template runs Umami 3.5.1 from the official image on its own Postgres 17. The default `admin`/`umami` password is replaced on first boot, so a fresh deploy is never left open with a well-known login.

The stack is two services: Umami and Postgres.

- **Upstream's image, pinned.** Umami runs the official `ghcr.io/umami-software/umami` image at a fixed release (3.5.1), not `latest`. A thin wrapper ([source](https://github.com/two-workspaces/umami)) adds one small script and changes nothing else. Upgrading means bumping the tag.
- **No default password.** Every new Umami database starts with the user `admin` and the password `umami`. Here a small script waits for Umami to start and changes that password to the generated `UMAMI_ADMIN_PASSWORD`. On later boots it does nothing.
- **Postgres 17 on a volume.** Websites, events, sessions and users live in Postgres. Umami waits for Postgres to accept connections before it starts and runs its migrations on every start.
- **Small.** Umami is one Node.js process with no queue or cache to run alongside it. Both services fit in Railway's smaller plans.
- **Healthchecked.** Railway's healthcheck calls `/api/heartbeat`, which answers once migrations are done and the server is up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Umami | [two-workspaces/umami](https://github.com/two-workspaces/umami) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Umami | 3000 | HTTP port Umami listens on - leave as is. |
| `HOSTNAME` | Umami | :: | Listen on IPv4 and IPv6 - leave as is. |
| `APP_SECRET` | Umami | (secret) | Signs login tokens and share links. Changing it signs everyone out. |
| `DATABASE_URL` | Umami | - | Postgres connection (private network) |
| `UMAMI_ADMIN_PASSWORD` | Umami | (secret) | Password for the admin user, generated at deploy time. Replaces the default admin/umami on first boot; change it in Umami afterwards (Settings -> Profile). |
| `TWO_FACTOR_ENCRYPTION_KEY` | Umami | - | Encrypts two-factor secrets (64 hex characters). Keep it, or users with 2FA can't sign in. |
| `POSTGRES_DB` | Postgres | umami | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/api/heartbeat`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/umami-web-analytics)
