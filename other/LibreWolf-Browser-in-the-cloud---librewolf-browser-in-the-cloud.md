# Deploy LibreWolf Browser in the cloud on Railway

LibreWolf remote browser: your own privacy-hardened browser in the cloud

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librewolf-browser-in-the-cloud)

## About

Your own LibreWolf web browser running in the cloud, streamed to any device. LibreWolf is a Firefox fork with telemetry removed and strong privacy settings out of the box. Your profile, logins and bookmarks are kept on a volume, so the browser is exactly as you left it every time you come back.

The template runs the open source LinuxServer.io image `librewolf:latest` as one Railway service. LibreWolf runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your LibreWolf profile, logins, bookmarks and extensions survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LibreWolf | `linuxserver/librewolf:latest` | Web service |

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

[View on Railway →](https://railway.com/deploy/librewolf-browser-in-the-cloud)
