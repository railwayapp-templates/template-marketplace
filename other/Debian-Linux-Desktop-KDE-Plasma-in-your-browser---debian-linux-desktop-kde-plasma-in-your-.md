# Deploy Debian Linux Desktop (KDE Plasma) in your browser on Railway

A full Debian KDE Plasma desktop in any browser, password protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/debian-linux-desktop-kde-plasma-in-your-)

## About

A full Debian Linux desktop with KDE Plasma that runs in the cloud and opens in any modern browser, on a laptop, tablet or phone. Install apps with apt, browse the web, edit documents and keep everything between sessions, all behind a username and password.

The template runs the open source LinuxServer.io image `webtop:debian-kde` as one Railway service. The Debian KDE Plasma desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Debian Desktop | `linuxserver/webtop:debian-kde` | Web service |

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

[View on Railway →](https://railway.com/deploy/debian-linux-desktop-kde-plasma-in-your-)
