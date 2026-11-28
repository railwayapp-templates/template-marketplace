# Deploy Arch Linux KDE Plasma Desktop in Your Browser on Railway

Arch Linux KDE Plasma desktop in a browser tab with a persistent home.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/arch-linux-kde-plasma-desktop-in-your-br)

## About

An Arch Linux desktop with KDE Plasma (Wayland) that you open in a browser tab. It comes with Chromium, the Dolphin file manager, the Konsole terminal, Kate and Discover. A generated password protects it, and your home directory (files, settings, browser profile) lives on a persistent volume.

A browser desktop needs a display server, a desktop session, a streaming server, a login in front of it, and storage that outlives rebuilds. This community template uses the linuxserver.io image `webtop` (arch-kde), which streams the desktop with Selkies over a single HTTPS WebSocket. Arch is a rolling release; the image is a snapshot of Arch on its build day (pinned release `arch-kde-2025-07-12-ls271`), and `sudo pacman -Syu` inside the desktop brings it up to date until the next redeploy. Railway runs its own init as PID 1, which the image's s6-overlay init refuses to run under, so a small start script brings up the image's own services under s6 supervision instead. nginx requires a login on every page except `/healthz`. `/config` (the home directory) is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Desktop | [baranberkay96/arch-kde-desktop-railway](https://github.com/baranberkay96/arch-kde-desktop-railway) (branch: main) (root: /services/desktop) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone of the desktop clock and apps, e.g. Europe/Istanbul. |
| `PORT` | 3000 | Port of the desktop's web server (nginx). The public domain and the healthcheck use it. 3001 and 8082 are used internally. |
| `TITLE` | Arch Linux KDE Plasma Desktop | Browser tab title of the desktop page. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). Min 8 chars, 12+ recommended. Without a valid one the login stays locked. |
| `CUSTOM_USER` | (secret) | Browser login name (letters, digits, . _ @ -). The Linux account inside the desktop is 'abc', with passwordless sudo. |
| `PACMAN_PACKAGES` | - | Optional. Arch packages (space-separated) reinstalled in the background after every redeploy, e.g. 'gimp vlc'. Installed from the Arch Archive snapshot that matches the image. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** arch-linux, archlinux, kde, plasma, linux-desktop · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/arch-linux-kde-plasma-desktop-in-your-br)
