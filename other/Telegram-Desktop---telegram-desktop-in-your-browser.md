# Deploy Telegram Desktop on Railway

Telegram Desktop in the cloud, always online, open it from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/telegram-desktop-in-your-browser)

## About

The Telegram Desktop app running in the cloud and streamed to any browser. Stay signed in on an always-on session you can open from any computer, with your session and downloads kept on a volume.

The template runs the open source LinuxServer.io image `telegram:latest` as one Railway service. Telegram Desktop runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your session, downloads and settings survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Telegram Desktop | `linuxserver/telegram:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the browser, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the browser runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the browser. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the browser runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the browser. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the browser. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/telegram-desktop-in-your-browser)
