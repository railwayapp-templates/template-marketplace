# Deploy Artifact Keeper on Railway

Self-hosted registry for Docker, npm, PyPI, Maven and 40+ formats

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-artifact-keeper-artifact-registry)

## About

Artifact Keeper is an open-source, self-hosted universal artifact registry for Docker and OCI images, npm, PyPI, Maven and other package formats.

This template deploys Artifact Keeper as four Railway services: a public Caddy proxy that routes traffic, a private backend, a private web UI, and a private postgres:18-alpine database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| artifact-keeper | `ghcr.io/onepush-dev/artifact-keeper-proxy:1.12.4` | Web service |
| web | `ghcr.io/onepush-dev/artifact-keeper-web:1.12.1` | Worker |
| backend | `ghcr.io/onepush-dev/artifact-keeper-backend:1.12.4` | Database |
| postgres | `postgres:18-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `BACKEND_URL` | web | - | Private URL the web UI uses to reach the backend API |
| `JWT_SECRET` | backend | (secret) | Generated secret that signs login and API tokens |
| `CORS_ORIGINS` | backend | - | Browser origin allowed to call the API; follows the public domain of the artifact-keeper service |
| `DATABASE_URL` | backend | - | Connection string for the bundled postgres service (private network) |
| `ADMIN_PASSWORD` | backend | (secret) | Generated password for the built-in admin account, applied when it is first created; change it in the UI afterwards |
| `AK_WEBHOOK_SECRET_KEY` | backend | (secret) | Generated 32-byte base64 key that encrypts webhook signing secrets at rest |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated password for the postgres superuser; referenced by the backend's DATABASE_URL |

## Configuration

- **Healthcheck:** `/proxyhealth`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-artifact-keeper-artifact-registry)
