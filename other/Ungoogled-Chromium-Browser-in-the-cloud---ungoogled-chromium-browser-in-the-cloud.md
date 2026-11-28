# Deploy Ungoogled Chromium Browser in the cloud on Railway

Ungoogled Chromium remote browser: your own private browser in the cloud

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ungoogled-chromium-browser-in-the-cloud)

## About

Your own Ungoogled Chromium web browser running in the cloud, streamed to any device. Ungoogled Chromium is Chromium with every dependency on Google web services removed. Your profile, logins and bookmarks are kept on a volume, so the browser is exactly as you left it every time you come back.

The template runs the open source LinuxServer.io image `ungoogled-chromium:latest` as one Railway service. Ungoogled Chromium runs inside a minimal desktop and is streamed to your browser over Railway's HTTPS domain on port 3000. HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, so your Ungoogled Chromium profile, logins, bookmarks and extensions survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ungoogled Chromium | `linuxserver/ungoogled-chromium:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the browser, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the browser runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the browser. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the browser runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the browser. Generated for you; copy it from Variables after deploy. |
| `CHROME_CLI` | --disable-dev-shm-usage | Extra browser command line flags. Keep --disable-dev-shm-usage: Railway's shared memory is small and tabs crash without it. |
| `CUSTOM_USER` | (secret) | Login username for the browser. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ungoogled-chromium-browser-in-the-cloud)
