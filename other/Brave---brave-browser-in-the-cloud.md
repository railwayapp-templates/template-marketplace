# Deploy Brave on Railway

Your own Brave browser in the cloud with ad blocking, from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/brave-browser-in-the-cloud)

## About

Your own Brave web browser running in the cloud, streamed to any device, with Brave's built-in ad and tracker blocking. Your profile, logins and bookmarks are kept on a volume, so the browser is exactly as you left it every time you come back.

The template runs the open source LinuxServer.io image `brave:latest` as one Railway service. Brave runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your Brave profile, logins, bookmarks and extensions survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Brave | `linuxserver/brave:latest` | Web service |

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

[View on Railway →](https://railway.com/deploy/brave-browser-in-the-cloud)
