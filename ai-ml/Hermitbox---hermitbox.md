# Deploy Hermitbox on Railway

Sandboxes for AI agents on hardware you own.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermitbox)

## About

Hermitbox runs sandboxes for AI agents on hardware you own.

This template deploys it as one service with one state volume: control, edge, node daemon, embedded Postgres and an object store in a single image. Once it answers /healthz, take the API key from the service's Variables, point the Hermitbox CLI at the service's address, and run `hermitbox run -- echo hello`.

Docs: https://docs.hermitbox.dev/v0.2.1/hosting/railway/

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermitbox | `ghcr.io/hermitbox/hermitbox:0.2.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port Hermitbox listens on. Leave it at 8080. |
| `HERMITBOX_PUBLIC_URL` | - | The service's public address, filled in from Railway's domain. |
| `HERMITBOX_HOSTING_PLATFORM` | railway | Tells Hermitbox it runs on Railway. Leave it as is. |
| `HERMITBOX_BOOTSTRAP_API_KEY` | (secret) | Your first API key, generated on deploy. Read it in the service's Variables and keep it secret. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/hermitbox`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermitbox)
