# Deploy Ubuntu Creative Desktop (XFCE + GIMP, Inkscape, Krita) in your browser on Railway

Ubuntu XFCE desktop with GIMP, Inkscape, Krita and Audacity, in a browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-creative-desktop-xfce-gimp-inksca)

## About

A lightweight Ubuntu XFCE desktop in the cloud with a free creative suite: GIMP for photos, Inkscape for vector art, Krita for painting and Audacity for audio. Open it in any browser and create from any device.

The template runs the open source LinuxServer.io image `webtop:ubuntu-xfce` as one Railway service. The Ubuntu XFCE desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu Creative Desktop | `linuxserver/webtop:ubuntu-xfce` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the desktop runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the desktop. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the desktop runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the desktop. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the desktop. |
| `DOCKER_MODS` | linuxserver/mods:universal-package-install | LinuxServer mod that installs the extra apps on boot. Do not change. |
| `INSTALL_PACKAGES` | gimp|inkscape|krita|audacity | Apps installed on every boot, separated by |. Add your own apt packages here. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ubuntu-creative-desktop-xfce-gimp-inksca)
