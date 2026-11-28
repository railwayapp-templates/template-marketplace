# Deploy Fedora on Railway

Fedora 44 Linux desktop (Xfce) in your browser. Password-gated, persistent.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fedora-linux)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fedora-linux?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=fedora-linux)

This template runs a full Fedora 44 desktop with the Xfce environment in the cloud, streamed to any device through the [linuxserver.io Webtop](https://docs.linuxserver.io/images/docker-webtop/) Selkies web interface. Open your Railway domain, log in, and you have a real Fedora desktop with a terminal, file manager, browser, `dnf` and `sudo`. Files and settings in the home directory persist between visits.

The service streams a GPU-less Xfce desktop over WebSockets with the linuxserver.io Selkies stack. Fedora also publishes Xfce as an official spin. Access is gated by HTTP basic auth (`CUSTOM_USER` and a generated `PASSWORD`), and the user's home persists on a volume at `/config`. Set `TITLE` to change the browser tab name.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fedora | `ghcr.io/two-workspaces/fedora:113fff5` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop. |
| `PORT` | 3000 | Port for Railway healthcheck probing. Do not change. |
| `TITLE` | Fedora | Browser tab title for the desktop. |
| `PASSWORD` | (secret) | Login password for the desktop session. This gates a full Linux desktop with sudo - keep it strong. |
| `CUSTOM_USER` | (secret) | Login username for the desktop session. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/fedora-linux)
