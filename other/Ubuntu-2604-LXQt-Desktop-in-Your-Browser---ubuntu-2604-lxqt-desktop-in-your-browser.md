# Deploy Ubuntu 26.04 LXQt Desktop in Your Browser on Railway

Lightweight Ubuntu 26.04 LXQt desktop in a browser tab, persistent home.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-2604-lxqt-desktop-in-your-browser)

## About

A light Ubuntu 26.04 LTS desktop with LXQt that you open in a browser tab. It comes with Chromium, the PCManFM-Qt file manager, QTerminal and FeatherPad, and needs less memory than KDE or XFCE. A generated password protects it, and your home directory (files, settings, browser profile) lives on a persistent volume.

A browser desktop needs a display server, a desktop session, a streaming server, a login in front of it, and storage that outlives rebuilds. This community template uses the linuxserver.io image `webtop` (pinned release `ubuntu-lxqt-8eee505a-ls6`), which streams the desktop with Selkies over a single HTTPS WebSocket. Railway runs its own init as PID 1, which the image's s6-overlay init refuses to run under, so a small start script brings up the image's own services under s6 supervision instead. nginx requires a login on every page except `/healthz`. `/config` (the home directory) is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Desktop | [baranberkay96/ubuntu-lxqt-desktop-railway](https://github.com/baranberkay96/ubuntu-lxqt-desktop-railway) (branch: main) (root: /services/desktop) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone of the desktop clock and apps, e.g. Europe/Istanbul. |
| `PORT` | 3000 | Port of the desktop's web server (nginx). The public domain and the healthcheck use it. 3001 and 8082 are used internally. |
| `TITLE` | Ubuntu 26.04 LXQt Desktop | Browser tab title of the desktop page. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). Min 8 chars, 12+ recommended. Without a valid one the login stays locked. |
| `CUSTOM_USER` | (secret) | Browser login name (letters, digits, . _ @ -). The Linux account inside the desktop is 'abc', with passwordless sudo. |
| `APT_PACKAGES` | - | Optional. Distribution packages (space-separated) reinstalled in the background after every redeploy, e.g. 'gimp vlc'. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** ubuntu, lxqt, linux-desktop, lightweight, remote-desktop · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ubuntu-2604-lxqt-desktop-in-your-browser)
