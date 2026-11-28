# Deploy Arch Linux Desktop (KDE Plasma) in your browser on Railway

A full Arch Linux KDE desktop you open in any browser, password protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/arch-linux-desktop-kde-plasma-in-your-br)

## About

A full Arch Linux desktop with KDE Plasma that runs in the cloud and opens in any modern browser, on a laptop, tablet or phone. Rolling release packages with pacman, a real KDE session, and files that persist between visits, all behind a username and password.

The template runs the open source LinuxServer.io Webtop image (arch-kde) as one Railway service. The desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two while KDE starts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Arch Linux Desktop | `linuxserver/webtop:arch-kde` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the desktop user runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the desktop. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the desktop user runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the desktop. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the desktop. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/arch-linux-desktop-kde-plasma-in-your-br)
