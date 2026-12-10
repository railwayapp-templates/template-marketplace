# Deploy GIMP | Desktop App in the Cloud on Railway

Image Editor; free Photoshop alternative. Password-gated, persistent.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gimp)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/gimp?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=gimp)

This template runs the full desktop [GIMP](https://www.gimp.org/) application in the cloud, streamed to any device through the [linuxserver.io](https://docs.linuxserver.io/images/docker-gimp/) Selkies web interface. Open your Railway domain, log in, and GIMP is running on the server with its files, settings and plugins persisted between visits.

GIMP is the open-source raster image editor for retouching, compositing and batch processing. The service streams a GPU-less desktop session over WebSockets with the linuxserver.io Selkies stack. Access is gated by HTTP basic auth (`CUSTOM_USER` / generated `PASSWORD`), and the application data persists on a volume at `/config`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gimp | [two-workspaces/gimp](https://github.com/two-workspaces/gimp) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop session. |
| `PORT` | 3000 | Port for Railway healthcheck probing. Do not change. |
| `PASSWORD` | (secret) | Login password for the desktop session. Keep it strong - this gates who can use your cloud GIMP. |
| `CUSTOM_USER` | (secret) | Login username for the desktop session. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/gimp)
