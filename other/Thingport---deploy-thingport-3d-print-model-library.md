# Deploy Thingport on Railway

Self-hosted 3D-print model library and importer

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-thingport-3d-print-model-library)

## About

Thingport is an open-source, self-hosted 3D print model library for MakerWorld, Printables and Thingiverse models.

Running Thingport on Railway keeps your models, plates, thumbnails and account data in services you control.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| frontend | `ghcr.io/onepush-dev/thingport-frontend:1.5.0-r2` | Web service |
| Postgres | `postgres:16-alpine@sha256:aa6cb33cf4c19c765cefcf48d96176258800870a9a1e930ad126200f9d825139` | Database |
| flaresolverr | `ghcr.io/onepush-dev/thingport-flaresolverr:3.5.2` | Worker |
| backend | `ghcr.io/onepush-dev/thingport-backend:1.5.0-r2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the postgres superuser. Railway generates it for each deploy. |
| `PUBLIC_URL` | backend | - | Public HTTPS address of the app, taken from the frontend's Railway domain. Used for links and federation. |
| `AUTH_SECRET` | backend | (secret) | Secret that signs login tokens. Railway generates it for each deploy. Changing it logs everyone out. |
| `CORS_ORIGINS` | backend | - | Browser origins allowed to call the API. Defaults to the frontend's public domain. |
| `DATABASE_URL` | backend | - | Postgres connection string for the backend, built from the Postgres service's password and private domain. |
| `FLARESOLVERR_URL` | backend | - | Private-network address of the FlareSolverr service that the backend uses for imports from Cloudflare-protected sites. |
| `THINGPORT_ADMIN_PASSWORD` | backend | (secret) | Password for the owner account (admin@example.com), created on first boot. Railway generates it for each deploy. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/app/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-thingport-3d-print-model-library)
