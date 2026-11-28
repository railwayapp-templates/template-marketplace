# Deploy OpenPost on Railway

Self-hosted social scheduler for X, LinkedIn, Threads and Bluesky

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-openpost-social-scheduler)

## About

This template deploys OpenPost, a self-hosted social media scheduler, as independent community packaging of getopenpost/openpost v7.42.2 (AGPL-3.0-only). It is not affiliated with or endorsed by OpenPost. SQLite and media live on one Railway volume.

Running OpenPost yourself means your posting calendar, your media library and your social account tokens live in a database you control instead of a hosted scheduler's servers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openpost | `ghcr.io/onepush-dev/openpost:v7.42.2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OPENPOST_APP_URL` | - | Public HTTPS origin of OpenPost; OAuth callbacks, passkeys and CORS derive from it. Update for a custom domain |
| `OPENPOST_JWT_SECRET` | (secret) | Generated key that signs login tokens |
| `OPENPOST_PUBLIC_URL` | - | Public base URL used for media links that social networks fetch; keep equal to the app URL |
| `OPENPOST_ENCRYPTION_KEY` | - | Generated key that encrypts stored social-account tokens; keep it stable |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-openpost-social-scheduler)
