# Deploy OpenPlate on Railway

Open-source, self-hosted food tracker and logger app (PWA)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openplate)

## About

OpenPlate is an open-source food diary and nutrition-tracking app. This template deploys its official container as a single web service, without a database or persistent volume. Diary data stays in users' browsers, and AI features use provider keys configured by each user.

The template runs `ghcr.io/lowcarbcheck/openplate:latest` on port `3000`, sets the app's public URL, and enables proxy awareness for Railway's reverse proxy. A health check uses `/healthcheck`. No database or server-side storage is required for this app-only setup. OpenPlate uses its default food database API endpoint, which has a limited anonymous quota; an API key can be added if your use case needs more capacity. The `latest` image tag follows upstream updates and may change between deployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenPlate | `ghcr.io/lowcarbcheck/openplate:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Host Port |
| `APP_URL` | - | Host Url |
| `TRUST_PROXY` | 1 | Keep 1 |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/openplate)
