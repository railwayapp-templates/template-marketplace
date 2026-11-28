# Deploy Microsoft Edge on Railway

Edge

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft-edge-1)

## About

For an interactive Microsoft Edge browser hosted on Railway, use [this Microsoft Edge template](https://railway.com/deploy/microsoft-edge-1). It runs the stable Linux browser package in an XFCE/noVNC desktop with a generated password, persistent profile and authenticated file downloads. A Microsoft account or AI API key is not required to open the browser. This supplies a Linux browser workspace, not Windows, GPU capacity or a free hosting plan.

- The official Microsoft Edge stable Linux package, pinned by version and verified with SHA-256.
- A lightweight XFCE desktop, terminal and noVNC client; usable from another browser.
- A generated 32-character password protecting the desktop, WebSocket connection and download listing.
- A Railway volume mounted at `/config` for the Edge profile, bookmarks, extensions, browsing history, desktop files and downloads.
- Daily and weekly volume backup schedules in the template.
- A health check covering X11, XFCE, the browser and the streaming processes, plus restart-on-failure and graceful shutdown.
- One public HTTP port behind Railway HTTPS. VNC and streaming backends stay on loopback. There is no public browser-debugging endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Microsoft Edge | [XavTo/Railway-Desktop-Pro](https://github.com/XavTo/Railway-Desktop-Pro) (branch: microsoft-edge) (root: /edge) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TZ` | Europe/Paris |
| `PORT` | 3000 |
| `PASSWORD` | (secret) |
| `CUSTOM_USER` | (secret) |
| `VNC_RESOLUTION` | 1440x900 |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/microsoft-edge-1)
