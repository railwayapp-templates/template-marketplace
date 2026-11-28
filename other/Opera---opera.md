# Deploy Opera on Railway

A private Opera cloud browser with remote desktop access

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opera)

## About

Opera is a Chromium-based web browser known for its customizable interface, built-in productivity tools, sidebar integrations, and browsing features. This Railway template deploys Opera as a persistent cloud browser with remote desktop access, powered by the LinuxServer.io Docker image and Selkies streaming technology, allowing you to access your browser workspace remotely.

Hosting Opera Browser on Railway allows you to run a fully functional desktop browser in the cloud without managing virtual machines, installing a graphical Linux desktop, or maintaining custom Docker repositories.

This template uses the LinuxServer.io Opera Docker image, which integrates Selkies for interactive remote desktop streaming. Railway manages container deployment, public networking, and HTTPS termination, while a persistent volume preserves browser profiles, bookmarks, extensions, and application settings across redeployments.

The deployment supports configurable authentication, desktop hardening, and shared memory allocation. Opera runs as a single containerized service without requiring external databases, making it suitable for remote browsing, web application testing, and cloud-based browser workspaces.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opera | `ghcr.io/linuxserver/opera:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone |
| `PGID` | 1000 | Application Group ID |
| `PORT` | 3000 | Railway HTTP Port |
| `PUID` | 1000 | Application User ID |
| `PASSWORD` | (secret) | Auto-generated Login Password |
| `CUSTOM_PORT` | 3000 | LinuxServer HTTP Port |
| `CUSTOM_USER` | (secret) | Web Login Username |
| `DISABLE_SUDO` | true | Disable Passwordless Sudo |
| `HARDEN_DESKTOP` | true | Restrict Desktop Features |
| `DISABLE_TERMINALS` | true | Disable Desktop Terminals |
| `SELKIES_ENABLE_SHARING` | false | Disable Session Sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/opera)
