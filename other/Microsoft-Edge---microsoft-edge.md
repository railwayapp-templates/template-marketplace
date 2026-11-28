# Deploy Microsoft Edge on Railway

Desktop Microsoft Edge streamed to any device. Password-gated, persistent.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft-edge)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/microsoft-edge?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=microsoft-edge)

This template runs a full desktop [Microsoft Edge](https://www.microsoft.com/edge) browser in the cloud, streamed to any device through the [linuxserver.io](https://docs.linuxserver.io/images/docker-msedge/) Selkies web interface. Open your Railway domain, log in, and you're inside a real browser running on the server — bookmarks, extensions, downloads, and sessions persist between visits.

The service streams a GPU-less desktop Microsoft Edge over WebSockets with the linuxserver.io Selkies stack. Access is gated by HTTP basic auth (`CUSTOM_USER` / generated `PASSWORD`), and the browser profile persists on a volume at `/config`. The `--disable-dev-shm-usage` flag is pre-set in `EDGE_CLI` so Microsoft Edge runs happily within Railway's container shared memory; append a URL there to open it at launch.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| edge | `ghcr.io/two-workspaces/edge:97c0af8` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the browser session. |
| `PORT` | 3000 | Port for Railway healthcheck probing. Do not change. |
| `EDGE_CLI` | --disable-dev-shm-usage --disable-gpu --disable-software-rasterizer --renderer-process-limit=2 | Extra browser flags. --disable-dev-shm-usage is required on Railway (small /dev/shm). The GPU and renderer flags keep tabs from running out of memory on 0.5 GB plans; they also turn off WebGL. Append URLs or more flags space-separated. |
| `PASSWORD` | (secret) | Login password for the browser session. Keep it strong - this gates who can use your cloud browser. |
| `CUSTOM_USER` | (secret) | Login username for the browser session. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/microsoft-edge)
