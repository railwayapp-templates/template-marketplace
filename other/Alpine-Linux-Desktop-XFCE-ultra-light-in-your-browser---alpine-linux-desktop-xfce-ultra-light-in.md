# Deploy Alpine Linux Desktop (XFCE, ultra light) in your browser on Railway

Alpine XFCE cloud desktop: the smallest, cheapest Linux desktop to run

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alpine-linux-desktop-xfce-ultra-light-in)

## About

An ultra light Linux desktop: XFCE on Alpine Linux, running in the cloud and opening in any modern browser. It is the smallest desktop image in the webtop family, so it pulls fast, starts in seconds and keeps your Railway usage cost as low as it gets.

The template runs the open source LinuxServer.io image `webtop:latest` as one Railway service. The Alpine Linux XFCE desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Alpine XFCE Desktop | `linuxserver/webtop:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the desktop runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the desktop. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the desktop runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the desktop. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the desktop. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/alpine-linux-desktop-xfce-ultra-light-in)
