# Deploy Client Gallery on Railway

Self-hosted photography portfolio with private client galleries

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/client-gallery)

## About

Client Gallery is a self-hosted website for photographers. It combines a public portfolio with private client galleries that can have a password, an expiry date and full-resolution downloads. Its admin area also handles jobs, PDF invoices and analytics. It's built with SvelteKit and SQLite and ships as a single Docker image.

Client Gallery runs as one container with everything on a persistent volume mounted at `/data`: the SQLite database, original photos and videos, generated thumbnails, themes and automatic database backups. This template deploys the published image, attaches the volume, generates an admin password and session secret, and gives the site an HTTPS address. After deploying, copy `ADMIN_PASSWORD` from the service's Variables tab and sign in at `/admin/login` as `admin`. Updating is a redeploy, which pulls the latest image; the database is backed up before any migration runs. Grow the volume as your photo library grows.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| henrybeedham/portfolio-gallery:latest | `ghcr.io/henrybeedham/portfolio-gallery:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the app listens on inside the container. Keep it at 3000 to match the public networking port. |
| `TRUST_PROXY` | true | Trust the X-Forwarded-* headers from Railway's proxy, so the app sees your site's real address and visitors' IP addresses (used for login rate limits). Leave it as "true" on Railway. |
| `ADMIN_PASSWORD` | (secret) | Password for the admin login at /admin/login (the username is "admin"). Generated randomly; copy it from this service's Variables tab after deploying, or replace it with your own. |
| `SESSION_SECRET` | (secret) | Secret used to sign login cookies. Generated randomly; leave it as it is. Changing it signs everyone out. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/client-gallery)
