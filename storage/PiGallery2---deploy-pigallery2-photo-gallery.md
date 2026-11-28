# Deploy PiGallery2 on Railway

Fast directory-first photo and video gallery you self-host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pigallery2-photo-gallery)

## About

This template deploys PiGallery2, an MIT-licensed, directory-first photo and video gallery, as one Railway service with one persistent volume. It is independent community packaging of bpatrik/pigallery2 3.8.0 (Copyright 2016 bpatrik), not affiliated with or endorsed by PiGallery2.

This template runs the unmodified upstream bpatrik/pigallery2 3.8.0 image, packaged as ghcr.io/onepush-dev/pigallery2:3.8.0 with a small start script that writes the first config on boot.

Railway handles the container, the public domain on port 8080, the /heartbeat health check and automatic restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pigallery2 | `ghcr.io/onepush-dev/pigallery2:3.8.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PIGALLERY2_ADMIN_PASSWORD` | (secret) | Generated password for the admin account, applied on first boot (stored hashed); change it later in Settings, Users |

## Configuration

- **Healthcheck:** `/heartbeat`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/deploy-pigallery2-photo-gallery)
