# Deploy Obsidian on Railway

The Obsidian desktop app in the cloud, open your vault from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/obsidian-in-your-browser)

## About

The full Obsidian desktop app running in the cloud and streamed to any browser. Open the same vault from a work laptop, a Chromebook or an iPad, with community plugins and themes, and without installing anything.

The template runs the open source LinuxServer.io image `obsidian:latest` as one Railway service. Obsidian runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your vaults, plugins and settings survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Obsidian | `linuxserver/obsidian:latest` | Web service |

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

[View on Railway →](https://railway.com/deploy/obsidian-in-your-browser)
