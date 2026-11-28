# Deploy Valet on Railway

AI-native homelab homepage with widgets and an assistant

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-valet-homepage)

## About

This template deploys Valet, an open-source, AI-native homelab homepage, as one Railway service with a single persistent volume.

Valet is MIT-licensed, open-source homelab homepage software, and this community template runs the unmodified Valet 0.6.1 image on Railway. This is independent community packaging, not affiliated with or endorsed by the upstream authors.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| valet | `ghcr.io/onepush-dev/valet:0.6.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `VALET_ADMIN_PASSWORD` | (secret) | Generated password for the admin owner account, created on first boot only |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-valet-homepage)
