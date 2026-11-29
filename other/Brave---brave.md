# Deploy Brave on Railway

Browse the web from any device with a private cloud browser.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/brave)

## About

Brave is a privacy-focused, Chromium-based web browser designed to provide fast browsing, built-in ad blocking, and protection against online tracking. This Railway template allows you to deploy Brave as a persistent cloud browser with remote desktop access, powered by the official LinuxServer.io Docker image and Selkies streaming technology.

Hosting Brave Browser on Railway allows you to run a fully functional browser in the cloud without managing virtual machines, configuring Linux desktop environments, or maintaining a GitHub repository.

This template uses the official LinuxServer.io Brave Docker image, which integrates Selkies for browser-based remote desktop streaming. Railway handles container deployment, networking, and HTTPS termination, while persistent storage preserves browser profiles, bookmarks, extensions, and settings across redeployments.

The deployment supports configurable authentication, desktop hardening, and shared memory allocation. With no external database or additional services required, Brave provides a convenient environment for remote browsing, web application testing, and maintaining a dedicated browser workspace.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| brave | `ghcr.io/linuxserver/brave:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Asia/Jakarta | Timezone |
| `PGID` | 1000 | Application Group ID |
| `PORT` | 3000 | Railway HTTP Port |
| `PUID` | 1000 | Application User ID |
| `PASSWORD` | (secret) | Auto-generated Login Password |
| `CUSTOM_PORT` | 3000 | LinuxServer Web Interface Port |
| `CUSTOM_USER` | (secret) | Web Login Username |
| `HARDEN_DESKTOP` | true | Restrict Desktop Features |
| `SELKIES_ENABLE_SHARING` | false | Disable Desktop Session Sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/brave)
