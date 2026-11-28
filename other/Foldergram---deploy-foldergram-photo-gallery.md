# Deploy Foldergram on Railway

Turn folders of photos and videos into a private Instagram-style gallery

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-foldergram-photo-gallery)

## About

Foldergram turns folders of photos and videos into a private, Instagram-style gallery you run yourself.

This template runs the unmodified upstream Foldergram 1.3.1 image (AGPL-3.0) as one Railway service with one volume at /app/data. It is independent community packaging, not affiliated with or endorsed by the Foldergram project. The upstream app port is 4141, which the template maps to Railway PORT 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| foldergram | `ghcr.io/onepush-dev/foldergram:1.3.1-r1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `CSRF_TRUSTED_ORIGINS` | - | Browser origin allowed for changes behind Railway's proxy; set to the service's public https domain. |
| `FOLDERGRAM_ADMIN_PASSWORD` | (secret) | Admin password, generated per deploy and applied on first start (change it later in Settings). |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-foldergram-photo-gallery)
