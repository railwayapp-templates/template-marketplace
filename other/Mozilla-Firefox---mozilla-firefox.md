# Deploy Mozilla Firefox on Railway

A private Mozilla Firefox cloud browser with remote desktop access

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mozilla-firefox)

## About

Mozilla Firefox is a free, open-source web browser developed by Mozilla, powered by the independent Gecko rendering engine. This Railway template allows you to deploy Firefox as a persistent cloud browser with remote desktop access, using the official LinuxServer.io Docker image and Selkies streaming technology, accessible through a web browser.

Hosting Mozilla Firefox on Railway enables you to run a fully functional web browser in the cloud without managing virtual machines, configuring Linux desktop environments, or maintaining custom Docker repositories.

This template uses the official LinuxServer.io Firefox Docker image, integrated with Selkies for browser-based remote desktop streaming. Railway handles container deployment, public networking, and HTTPS termination, while persistent storage preserves browser profiles, bookmarks, extensions, and settings across deployments.

The deployment supports configurable authentication, desktop hardening, and shared memory allocation. With no external database or additional services required, Firefox can serve as a personal cloud browser, remote browsing environment, or browser compatibility testing workspace.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| firefox | `ghcr.io/linuxserver/firefox:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Asia/Jakarta | Timezone |
| `PGID` | 1000 | Application Group ID |
| `PORT` | 3000 | Railway HTTP Port |
| `PUID` | 1000 | Application User ID |
| `PASSWORD` | (secret) | Auto-generated Password |
| `CUSTOM_PORT` | 3000 | LinuxServer HTTP Port |
| `CUSTOM_USER` | (secret) | Login Username |
| `HARDEN_DESKTOP` | true | Desktop Hardening |
| `SELKIES_ENABLE_SHARING` | false | Disable Session Sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mozilla-firefox)
