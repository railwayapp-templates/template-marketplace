# Deploy Ubuntu Desktop (LXQt, lightweight) in your browser on Railway

Ubuntu LXQt cloud PC: a light remote desktop in any browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-desktop-lxqt-lightweight-in-your-)

## About

A lightweight Ubuntu desktop with LXQt that runs in the cloud and opens in any modern browser. LXQt looks clean and modern but uses very little memory, so it stays snappy on small Railway plans and keeps your usage cost low.

The template runs the open source LinuxServer.io image `webtop:ubuntu-lxqt` as one Railway service. The Ubuntu LXQt desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu LXQt Desktop | `linuxserver/webtop:ubuntu-lxqt` | Web service |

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

[View on Railway →](https://railway.com/deploy/ubuntu-desktop-lxqt-lightweight-in-your-)
