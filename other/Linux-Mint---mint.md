# Deploy Linux Mint on Railway

Linux Mint 22.3 Xfce desktop in your browser. Password-gated, persistent.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mint)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mint?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mint)

This template runs a Linux Mint 22.3 "Zena" desktop with the Xfce edition's look in the cloud, streamed to any device through the [linuxserver.io](https://www.linuxserver.io/) Selkies web interface. Open your Railway domain, log in, and you get Mint's Whisker menu, Mint-Y theme and wallpaper, plus Firefox, a terminal, a file manager and `sudo`. Files and settings in your home directory persist between visits.

The image is built the way Mint itself is built: from Linux Mint 22.3's official package repository on the Ubuntu 24.04 base that Mint uses. It ships Mint's `base-files`, so `/etc/os-release` says Linux Mint, along with Mint's Xfce defaults, themes and icons, and Mint's own Firefox build. Selkies streams the GPU-less desktop over WebSockets. Access is gated by HTTP basic auth (`CUSTOM_USER` and a generated `PASSWORD`), and your home persists on a volume at `/config`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| linux-mint | `ghcr.io/two-workspaces/linux-mint:7d82083` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop. |
| `PORT` | 3000 | Port for Railway healthcheck probing. Do not change. |
| `TITLE` | Linux Mint | Browser tab title for the desktop. |
| `PASSWORD` | (secret) | Login password for the desktop session. This gates a full Linux desktop with sudo - keep it strong. |
| `CUSTOM_USER` | (secret) | Login username for the desktop session. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mint)
