# Deploy Webtop (Debian Xfce) on Railway

Full Linux desktop in your browser, with Chromium and persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/webtop-debian-xfce)

## About

[LinuxServer Webtop](https://docs.linuxserver.io/images/docker-webtop/) runs a full Debian Xfce desktop in a container and streams it to your browser over HTTPS. Chromium, a terminal and a file manager are ready to use as soon as you sign in.

Webtop is a single container. Railway pulls the pinned LinuxServer image, mounts a volume at `/config` for the desktop user's home folder, and serves the desktop on a public domain with HTTPS at Railway's edge. The login prompt uses `CUSTOM_USER` and a `PASSWORD` generated for each deploy; find both in the service's Variables tab.

The desktop includes a terminal with passwordless `sudo`, so treat the password as root access.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| webtop | `ghcr.io/linuxserver/webtop:debian-xfce-99bab742-ls224` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone for the desktop, e.g. Asia/Singapore. |
| `PGID` | 1000 | Group ID the desktop runs as. Leave at 1000. |
| `PORT` | 3000 | Port Railway routes traffic to. Leave at 3000. |
| `PUID` | 1000 | User ID the desktop runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Password for the desktop's login prompt. Generated on deploy; find it in the Variables tab. |
| `CUSTOM_USER` | (secret) | Username for the desktop's login prompt. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/webtop-debian-xfce)
