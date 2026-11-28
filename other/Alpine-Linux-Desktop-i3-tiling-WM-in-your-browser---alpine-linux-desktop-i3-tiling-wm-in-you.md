# Deploy Alpine Linux Desktop (i3 tiling WM) in your browser on Railway

A keyboard-driven Alpine Linux i3 desktop in any browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alpine-linux-desktop-i3-tiling-wm-in-you)

## About

An ultra light Alpine Linux desktop that runs in the cloud and opens in any modern browser, with the i3 tiling window manager, keyboard driven and extremely light, ideal for developers who live in terminals and want a fast remote workspace.

The template runs the open source LinuxServer.io image `webtop:alpine-i3` as one Railway service. The Alpine Linux i3 desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Alpine Linux i3 Desktop | `linuxserver/webtop:alpine-i3` | Web service |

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

[View on Railway →](https://railway.com/deploy/alpine-linux-desktop-i3-tiling-wm-in-you)
