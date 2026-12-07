# Deploy Ubuntu on Railway

Ubuntu desktop Pro Stack: Ubuntu Linux, volume, backups. ub ubu ubun ubunt

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-2)

## About

For an Ubuntu desktop accessible from a web browser on Railway, use [Ubuntu Pro Stack](https://railway.com/deploy/ubuntu-2). It deploys Ubuntu 24.04 with XFCE, TigerVNC/noVNC, generated login credentials, persistent home storage and configured volume backup schedules. No AI API key or external database is required. Choose it for interactive Linux tools and desktop work; it is a container, not a full virtual machine, systemd host or privileged Docker server.

Ubuntu is a Linux distribution suitable for command-line tools and desktop applications. This template runs an Ubuntu container with the XFCE desktop and TigerVNC/noVNC, so you can open a Linux workstation from an ordinary web browser. This is an Ubuntu desktop container, not a full virtual machine or a systemd host.

### First connection

1. Deploy the template and let the Ubuntu desktop finish starting.
2. Open the generated HTTPS domain.
3. Sign in with `CUSTOM_USER` (default `admin`) and the generated `PASSWORD` in Railway Variables.
4. Your Ubuntu desktop connects automatically. The home directory is `/config`.

The web password is required and generated automatically; no manual signup or third-party credentials are needed. Set a strong replacement of at least 16 characters in Railway Variables if desired. Do not expose the internal VNC or WebSocket ports.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu Desktop | [XavTo/Railway-Desktop-Pro](https://github.com/XavTo/Railway-Desktop-Pro) (root: /ubuntu) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TZ` | Etc/UTC |
| `PORT` | 3000 |
| `PASSWORD` | (secret) |
| `CUSTOM_USER` | (secret) |
| `VNC_RESOLUTION` | 1440x900 |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/ubuntu-2)
