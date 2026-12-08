# Deploy Ubuntu on Railway

A real XFCE Ubuntu desktop in the browser, not just a web terminal.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-linux-web-desktop)

## About

![Ubuntu XFCE desktop in the browser](https://vaze.up.railway.app/api/hosting/railway-templates/ubuntu-desktop-web-gui/ubuntu-desktop.png)

![Ubuntu desktop with a terminal and Chromium open](https://vaze.up.railway.app/api/hosting/railway-templates/ubuntu-desktop-web-gui/ubuntu-desktop-terminal-chromium.png)

Ubuntu Desktop is a full XFCE graphical desktop that runs in your browser, not a
terminal. It gives you a real Linux GUI with a file manager, a browser, audio and
a shared clipboard, reachable from any device at a URL, with no VNC client, SSH
key or local VM.

Deploying runs a single container built from `linuxserver/webtop:ubuntu-xfce`,
which serves the entire desktop over one HTTP port through Selkies' own web server.
Deploys complete in under a minute.

The deploy is gated on a healthcheck at `/api/health`, which Selkies answers with
a plain `OK` and no login. Every other path, including `/`, stays behind auth.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| desktop | `linuxserver/webtop:ubuntu-xfce` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Timezone for the desktop clock, e.g. Europe/Amsterdam. |
| `PGID` | 1000 | Group ID owning /config. Leave at 1000 unless you wipe the volume. |
| `PORT` | 3000 | Port Railway routes to. Must stay 3000, the port the image binds. |
| `PUID` | 1000 | User ID owning /config. Leave at 1000 unless you wipe the volume. |
| `TITLE` | Ubuntu Desktop | Browser tab title shown for the desktop. |
| `PASSWORD` | (secret) | Password for the desktop's browser login |
| `CUSTOM_USER` | (secret) | Username for the desktop's browser login. |

## Configuration

- **Start command:** `/bin/sh -c 'rm -f /etc/apt/apt.conf.d/20packagekit; exec /init'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ubuntu-linux-web-desktop)
