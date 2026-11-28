# Deploy TREK Travel Planner on Railway

Self-hosted collaborative travel planner: trips, maps, budgets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-trek-travel-planner)

## About

This template deploys one TREK service running the unmodified upstream mauriceboe/trek 5.1.0 image with a single volume for data and uploads.

This template runs a TREK instance on Railway using the unmodified upstream mauriceboe/trek 5.1.0 image, with one service and one volume mounted at /app/storage.

Railway handles the container build, the public HTTPS domain, restarts on failed health checks, and the volume itself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TREK | `mauriceboe/trek:5.1.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_URL` | - | Public HTTPS URL of this TREK instance, used for links in emails and OIDC |
| `ADMIN_PASSWORD` | (secret) | Generated first-boot password for admin@trek.local (TREK asks you to change it) |
| `ENCRYPTION_KEY` | - | Generated 64-hex key that encrypts stored secrets at rest; keep it with backups |
| `ALLOWED_ORIGINS` | - | Origins allowed for CORS and email links (this service's domain) |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; S=/app/storage; mkdir -p "$S/data/logs" "$S/uploads"; for d in data uploads; do if [ ! -L "/app/$d" ]; then cp -an "/app/$d/." "$S/$d/"; rm -rf "/app/$d"; ln -s "$S/$d" "/app/$d"; fi; done; if [ "$(stat -c %u "$S/data")" != "$(id -u node)" ] || [ "$(stat -c %u "$S/uploads")" != "$(id -u node)" ]; then chown -R node:node "$S"; fi; export ADMIN_EMAIL="${ADMIN_EMAIL:-admin@trek.local}" TZ="${TZ:-UTC}"; exec dumb-init -- /usr/local/bin/trek-entrypoint'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-trek-travel-planner)
