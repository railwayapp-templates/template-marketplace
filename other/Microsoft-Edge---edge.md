# Deploy Microsoft Edge on Railway

A private Microsoft Edge browser in the cloud, from any device.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/edge)

## About

Microsoft Edge is a Chromium-based web browser developed by Microsoft, offering modern web compatibility, performance, and productivity features. This Railway template runs Microsoft Edge in a cloud-hosted Linux environment using the official LinuxServer.io Docker image, providing browser-based remote desktop access, persistent user profiles, and an accessible workspace from virtually any device.

Hosting Microsoft Edge on Railway allows you to run a complete browser desktop in the cloud without managing a virtual machine, configuring a desktop environment, or maintaining a custom Docker repository.

This template uses the official LinuxServer.io Microsoft Edge Docker image, powered by Selkies for browser-based desktop streaming. Railway handles container deployment, networking, and HTTPS termination, while a persistent volume preserves browser settings, bookmarks, and local files across deployments.

The deployment supports configurable authentication, shared memory allocation, and browser launch options. It requires no external database or additional services, making it suitable for remote browsing, browser compatibility testing, and personal cloud workspaces.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| msedge | `ghcr.io/linuxserver/msedge:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Timezone |
| `PGID` | 1000 | Application Group ID |
| `PORT` | 3000 | Railway HTTP Port |
| `PUID` | 1000 | Application User ID |
| `EDGE_CLI` | --disable-dev-shm-usage | Chromium Shared Memory Workaround |
| `PASSWORD` | (secret) | Auto-generated Login Password |
| `CUSTOM_PORT` | 3000 | LinuxServer Web Interface Port |
| `CUSTOM_USER` | (secret) | Web Login Username |
| `HARDEN_DESKTOP` | false | Disable hardening → more features |
| `SELKIES_ENABLE_SHARING` | true | Enable desktop session sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/edge)
