# Deploy Homarr on Railway

A simple, yet powerful dashboard for your server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/_c4Kr9)

## About

Homarr runs as one container and stores its data in the mounted `/appdata` volume, so configuration survives redeploys. No external database or other services are required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homarr | `ghcr.io/homarr-labs/homarr:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the Homarr web server listens on inside the container. Default 3000. |
| `HOSTNAME` | 0.0.0.0 | Network interface Homarr binds to. Default 0.0.0.0 accepts traffic from all interfaces. |
| `SECRET_ENCRYPTION_KEY` | (secret) | Key used to encrypt secrets stored in Homarr. Generated automatically. Keep it unchanged after the first deploy. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/appdata`

**Category:** Starters · **Verified:** Yes · **Tags:** dashboard, self-hosted, homepage, starter

[View on Railway →](https://railway.com/deploy/_c4Kr9)
