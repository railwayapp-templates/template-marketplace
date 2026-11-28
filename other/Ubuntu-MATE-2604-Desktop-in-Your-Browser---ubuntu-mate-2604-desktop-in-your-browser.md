# Deploy Ubuntu MATE 26.04 Desktop in Your Browser on Railway

Ubuntu MATE 26.04 desktop in a browser tab with a persistent home.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-mate-2604-desktop-in-your-browser)

## About

An Ubuntu MATE 26.04 LTS desktop that you open in a browser tab: the classic two-panel MATE layout with the Brisk menu, Caja, MATE Terminal, Pluma, Atril and Chromium. It is light, quick and familiar to anyone who used GNOME 2. A generated password protects it, and your home directory (files, settings, browser profile) lives on a persistent volume.

A browser desktop needs a display server, a desktop session, a streaming server, a login in front of it, and storage that outlives rebuilds. This community template uses the linuxserver.io image `webtop` (ubuntu-mate), which streams the desktop with Selkies over a single HTTPS WebSocket. The pinned release is `ubuntu-mate-c8975261-ls295`. MATE runs on X11 and is the lightest desktop in this family, which leaves more of a small plan's RAM to your apps. Railway runs its own init as PID 1, which the image's s6-overlay init refuses to run under, so a small start script brings up the image's own services under s6 supervision instead. nginx requires a login on every page except `/healthz`. `/config` (the home directory) is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Desktop | [baranberkay96/ubuntu-mate-desktop-railway](https://github.com/baranberkay96/ubuntu-mate-desktop-railway) (branch: main) (root: /services/desktop) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone of the desktop clock and apps, e.g. Europe/Istanbul. |
| `PORT` | 3000 | Port of the desktop's web server (nginx). The public domain and the healthcheck use it. 3001 and 8082 are used internally. |
| `TITLE` | Ubuntu MATE 26.04 Desktop | Browser tab title of the desktop page. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). Min 8 chars, 12+ recommended. Without a valid one the login stays locked. |
| `CUSTOM_USER` | (secret) | Browser login name (letters, digits, . _ @ -). The Linux account inside the desktop is 'abc', with passwordless sudo. |
| `APT_PACKAGES` | - | Optional. Ubuntu packages (space-separated) reinstalled in the background after every redeploy, e.g. 'gimp vlc'. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** ubuntu, ubuntu-mate, mate, linux-desktop, remote-desktop · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ubuntu-mate-2604-desktop-in-your-browser)
