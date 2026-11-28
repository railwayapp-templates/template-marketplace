# Deploy Vivaldi on Railway

A private Vivaldi cloud browser with remote desktop access

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vivaldi)

## About

Vivaldi is a highly customizable, Chromium-based web browser developed by Vivaldi Technologies. It combines modern web compatibility with advanced tab management, built-in productivity tools, and extensive interface customization. This Railway template deploys Vivaldi as a persistent cloud browser with remote desktop access, powered by LinuxServer.io and Selkies streaming technology.

Hosting Vivaldi Browser on Railway allows you to run a fully functional desktop browser in the cloud without managing virtual machines, installing a graphical desktop environment, or maintaining a custom Docker repository.

This template uses the LinuxServer.io Vivaldi Docker image, which includes Selkies for interactive browser-based desktop streaming. Railway manages container deployment, public networking, and HTTPS termination, while persistent storage preserves browser profiles, bookmarks, extensions, and application settings across redeployments.

The deployment supports configurable authentication, desktop hardening, and shared memory allocation. Vivaldi runs as a single containerized service without requiring an external database, making it suitable for remote browsing, productivity workflows, and browser compatibility testing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vivaldi | `ghcr.io/linuxserver/vivaldi:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Default Timezone (UTC) |
| `PGID` | 1000 | Application Group ID |
| `PORT` | 3000 | Railway HTTP Port |
| `PUID` | 1000 | Application User ID |
| `MAX_RES` | 1920x1080 | Maximum Desktop Resolution (1080p) |
| `PASSWORD` | (secret) | Auto-generated Login Password |
| `CUSTOM_PORT` | 3000 | LinuxServer HTTP Port |
| `CUSTOM_USER` | (secret) | Web Login Username |
| `HARDEN_DESKTOP` | true | Restrict Desktop Features |
| `SELKIES_ENABLE_SHARING` | false | Disable Desktop Session Sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/vivaldi)
