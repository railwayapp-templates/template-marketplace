# Deploy Fedora Desktop (XFCE, lightweight) in your browser on Railway

Fedora XFCE cloud desktop: light and up to date, in any browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fedora-desktop-xfce-lightweight-in-your-)

## About

A lightweight Fedora desktop with XFCE that runs in the cloud and opens in any modern browser. You get Fedora's fresh packages with a desktop that needs far less memory than GNOME or KDE, so it stays snappy on small Railway plans.

The template runs the open source LinuxServer.io image `webtop:fedora-xfce` as one Railway service. The Fedora XFCE desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Fedora XFCE Desktop | `linuxserver/webtop:fedora-xfce` | Web service |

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

[View on Railway →](https://railway.com/deploy/fedora-desktop-xfce-lightweight-in-your-)
