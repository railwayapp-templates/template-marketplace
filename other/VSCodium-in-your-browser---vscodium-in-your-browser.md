# Deploy VSCodium in your browser on Railway

The VSCodium code editor desktop app in the cloud, from any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vscodium-in-your-browser)

## About

VSCodium, the telemetry-free build of VS Code, running as a full desktop app in the cloud and streamed to any browser. Write and run code from any device with extensions and a terminal, while your projects stay on a volume.

The template runs the open source LinuxServer.io image `vscodium:latest` as one Railway service. VSCodium runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your projects, extensions and settings survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| VSCodium | `linuxserver/vscodium:latest` | Web service |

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

[View on Railway →](https://railway.com/deploy/vscodium-in-your-browser)
