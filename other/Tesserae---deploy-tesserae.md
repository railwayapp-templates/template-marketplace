# Deploy Tesserae on Railway

E-ink dashboard server: compose, render, and HTTP-pull panels

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-tesserae)

## About

Tesserae is a self-hosted e-ink dashboard server: compose dashboards in a browser and let HTTP-pulling panels show the rendered frames.

Running Tesserae on Railway gives you your own copy of the server, with your dashboards, settings, schedules and render cache kept on a volume attached to the service at /app/data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tesserae | `ghcr.io/onepush-dev/tesserae:0.511.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TESSERAE_SECRET_KEY` | (secret) | 64-hex-character key that encrypts plugin and integration secrets at rest, generated per deploy. Keep it stable. |
| `TESSERAE_ADMIN_PASSWORD` | (secret) | Admin password, generated per deploy and written on first boot only. Sign in with it, then change it in Settings, System, Authentication if you like. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-tesserae)
