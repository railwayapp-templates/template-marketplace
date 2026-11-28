# Deploy Vivaldi on Railway

Vivaldi cloud browser: your own Vivaldi, open it from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vivaldi-browser-in-the-cloud)

## About

Your own Vivaldi web browser running in the cloud, streamed to any device. Vivaldi's tab stacks, tiling, notes and built-in tracker blocking come ready to use. Your profile, logins and bookmarks are kept on a volume, so the browser is exactly as you left it every time you come back.

The template runs the open source LinuxServer.io image `vivaldi:latest` as one Railway service. Vivaldi runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your Vivaldi profile, logins, bookmarks and extensions survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vivaldi | `linuxserver/vivaldi:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the browser, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the browser runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the browser. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the browser runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the browser. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the browser. |
| `VIVALDI_CLI` | --disable-dev-shm-usage | Extra browser command line flags. Keep --disable-dev-shm-usage: Railway's shared memory is small and tabs crash without it. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/vivaldi-browser-in-the-cloud)
