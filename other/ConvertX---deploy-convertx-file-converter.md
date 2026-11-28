# Deploy ConvertX on Railway

Private file conversion for images, video, audio and documents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-convertx-file-converter)

## About

This template deploys the open-source ConvertX file converter as one Railway service with the owner account pre-created, so nobody can claim the first account on your domain.

Your files stay in your own Railway project, not a third-party conversion site.

Railway handles the build, HTTPS, restarts and the volume. Keep one replica, since local state does not spread across instances.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| convertx | `ghcr.io/onepush-dev/convertx:v0.20.0-r2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `JWT_SECRET` | (secret) | Secret that signs ConvertX login session tokens (generated, 64 chars); keep it stable so sessions survive redeploys |
| `CONVERTX_ADMIN_PASSWORD` | (secret) | Password for the owner account admin@example.com, created on a private port before the public URL opens (generated, 24 chars) |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-convertx-file-converter)
