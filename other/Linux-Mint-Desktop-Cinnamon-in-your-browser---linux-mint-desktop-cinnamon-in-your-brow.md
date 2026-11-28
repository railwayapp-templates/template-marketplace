# Deploy Linux Mint Desktop (Cinnamon) in your browser on Railway

Linux Mint 22.3 with the real Cinnamon desktop in any browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linux-mint-desktop-cinnamon-in-your-brow)

## About

Linux Mint with its flagship Cinnamon desktop, running in the cloud and opening in any modern browser. Familiar for anyone coming from Windows: a start menu, taskbar, Nemo file manager and Firefox, all set up the Mint way.

The template runs an open source image built on the LinuxServer.io Selkies base with Linux Mint's own repository, so you get Mint 22.3 "Zena" packages, the Cinnamon desktop, Nemo, the Mint-Y theme and Mint's Firefox build. Cinnamon runs in its software rendering mode, since cloud servers have no GPU. The desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The image is rebuilt every week with the latest Mint and Ubuntu updates. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Linux Mint Cinnamon | `ghcr.io/nerminsabanovic31/linux-mint-cinnamon:latest` | Web service |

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

[View on Railway →](https://railway.com/deploy/linux-mint-desktop-cinnamon-in-your-brow)
