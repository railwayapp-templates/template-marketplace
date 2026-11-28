# Deploy Google Chrome on Railway

A private Google Chrome cloud browser with remote desktop access

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chrome)

## About

Google Chrome is a widely used web browser developed by Google, built on the Chromium engine for fast, secure, and compatible web browsing. This Railway template deploys Google Chrome as a persistent cloud browser with remote desktop access, powered by the LinuxServer.io Docker image and Selkies streaming technology.

Hosting Google Chrome on Railway allows you to run a fully functional browser in the cloud without managing virtual machines, installing desktop environments, or maintaining a custom GitHub repository.

This template uses the LinuxServer.io Google Chrome Docker image, featuring Selkies for browser-based remote desktop streaming. Railway handles container deployment, networking, and HTTPS termination, while a persistent volume preserves browser profiles, bookmarks, extensions, and settings across redeployments.

The deployment supports configurable authentication, shared memory allocation, and desktop hardening. Google Chrome runs as a single containerized service without requiring external databases or additional infrastructure, making it suitable for remote browsing, web application testing, and persistent cloud workspaces.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| chrome | `ghcr.io/linuxserver/chrome:latest` | Web service |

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
| `HARDEN_DESKTOP` | true | Restrict Desktop Features |
| `SELKIES_ENABLE_SHARING` | false | Disable Desktop Session Sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/chrome)
