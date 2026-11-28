# Deploy Umami on Railway

Privacy-focused, cookie-free Google Analytics alternative with Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/umami-4)

## About

Umami is an open-source, privacy-focused web analytics tool. It tracks page views, visitors, referrers, devices, countries and custom events without cookies, and keeps all data in your own Postgres database. A simple, fast alternative to Google Analytics that is GDPR friendly out of the box.

This template runs the official Umami image (pinned to a stable release) next to a Railway Postgres database. Umami connects over the private network, runs its database migrations automatically on every start and exposes its dashboard and tracker script on a public domain. A random `APP_SECRET` is generated for you. The Umami service is stateless, so redeploys and upgrades only touch the database through Umami's own migrations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| umami | [railtools/umami](https://github.com/railtools/umami) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | umami | 3000 | Port Umami listens on. Keep 3000, it matches the public domain. |
| `APP_SECRET` | umami | (secret) | Random secret used to sign logins and hash visitor data. Generated for you; do not change it after launch. |
| `DATABASE_URL` | umami | - | Postgres connection string for Umami. Points at the included Postgres service. |
| `TWO_FACTOR_ENCRYPTION_KEY` | umami | - | 64-character hex key that enables two-factor authentication. Generated for you. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/umami-4)
