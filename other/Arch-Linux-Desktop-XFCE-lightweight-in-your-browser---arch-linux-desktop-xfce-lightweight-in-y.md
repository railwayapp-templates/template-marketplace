# Deploy Arch Linux Desktop (XFCE, lightweight) in your browser on Railway

A light, rolling-release Arch XFCE desktop in any browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/arch-linux-desktop-xfce-lightweight-in-y)

## About

A lightweight Arch Linux desktop with XFCE that runs in the cloud and opens in any modern browser. Arch's rolling release gives you the newest software, and XFCE keeps memory use low, so it stays snappy on small Railway plans.

The template runs the open source LinuxServer.io image `webtop:arch-xfce` as one Railway service. The Arch Linux XFCE desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Arch XFCE Desktop | `linuxserver/webtop:arch-xfce` | Web service |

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

[View on Railway →](https://railway.com/deploy/arch-linux-desktop-xfce-lightweight-in-y)
