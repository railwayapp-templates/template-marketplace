# Deploy Umami v3 Privacy-First Web Analytics on Railway

Cookie-free Google Analytics alternative with Postgres and a secure login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/umami-v3-privacy-first-web-analytics)

## About

Umami is an open-source, privacy-focused alternative to Google Analytics: page views, visitors, referrers, events, funnels and more, without cookies or personal data. This community template runs Umami v3.5.0 with Postgres, and replaces the public default login (admin/umami) with a generated password before the dashboard goes online.

Umami needs one Node.js service and a PostgreSQL database. Its database migration creates an administrator with the well-known password `umami`, so a fresh public instance can be taken over by anyone who logs in first. This template sets your own generated password on that account during boot, before the server listens, and checks it on every deploy. The Umami version is pinned by tag and digest, Umami waits for Postgres on a cold start instead of crash-looping, migrations retry while the database finishes starting, and telemetry is off. Measured on Railway: about 0.1-0.3 GB of RAM for Umami and under 0.1 GB for Postgres, so it runs on every plan, Free included.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Umami | [baranberkay96/umami-railway](https://github.com/baranberkay96/umami-railway) (branch: main) (root: /services/umami) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Umami | 3000 | Port Umami listens on and Railway health-checks. |
| `APP_SECRET` | Umami | (secret) | Signs login tokens and hashes visitor sessions. Changing it logs everyone out and starts new visitor sessions. |
| `DATABASE_URL` | Umami | - | Postgres connection over Railway's private network. |
| `DISABLE_TELEMETRY` | Umami | 1 | No anonymous telemetry to Umami. |
| `UMAMI_ADMIN_PASSWORD` | Umami | (secret) | Password of the Umami user "admin", generated at deploy (8-72 characters). Replaces the public default admin/umami before the server starts. |
| `UMAMI_ADMIN_PASSWORD_SYNC` | Umami | (secret) | false: the variable is applied once, later changes in Umami's settings are kept. true: re-apply UMAMI_ADMIN_PASSWORD on every deploy (use it to reset a forgotten password). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/heartbeat`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Tags:** umami, analytics, web-analytics, privacy, gdpr · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/umami-v3-privacy-first-web-analytics)
