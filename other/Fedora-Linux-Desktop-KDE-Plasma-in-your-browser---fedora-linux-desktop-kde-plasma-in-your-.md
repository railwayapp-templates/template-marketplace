# Deploy Fedora Linux Desktop (KDE Plasma) in your browser on Railway

A full Fedora KDE desktop you open in any browser, password protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fedora-linux-desktop-kde-plasma-in-your-)

## About

A full Fedora Linux desktop with KDE Plasma that runs in the cloud and opens in any modern browser, on a laptop, tablet or phone. Install apps with dnf, browse the web, edit documents and keep everything between sessions, all behind a username and password.

The template runs the open source LinuxServer.io Webtop image (fedora-kde) as one Railway service. The desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, which is the desktop user's home folder, so your files, settings and installed browser profiles survive restarts and redeploys. The first boot takes a minute or two while KDE starts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Fedora Desktop | `linuxserver/webtop:fedora-kde` | Web service |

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
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/fedora-linux-desktop-kde-plasma-in-your-)
