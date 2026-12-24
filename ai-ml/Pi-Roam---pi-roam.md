# Deploy Pi Roam on Railway

Self-host Pi Roam: your always-on AI agent workspace, on any device

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pi-roam)

## About

[Pi Roam](https://pi.dev/roam) is Earendil's open-source workspace for AI agents. It ships with a coding app and lets agents build their own plugins and apps. Run it on an always-on server, then open it from any browser on your laptop, phone or tablet and pick up where you left off.

![Pi Roam on Railway: Coding app and model providers](https://raw.githubusercontent.com/dielect/pi-roam-railway/main/assets/pi-roam-desktop.png)

Pi Roam is a server that keeps your sessions, sign-ins and files. By default it listens on localhost only, so reaching it from a phone normally needs a tunnel. This template gives it a public HTTPS domain, WebSockets, a health check and a persistent volume in one service. There is no default password: you sign in with a one-time link from the deploy logs. Agents run commands inside this container instead of on your personal computer.

This is an unofficial community template that installs the unmodified upstream release. Pi Roam is still an alpha, so keep backups.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Pi Roam | `ghcr.io/dielect/pi-roam-railway:1.11.0-de4b328` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port behind the public domain.  Leave as is. |
| `ROAM_VERSION` | 1.11.0 | Pi Roam release to run, such as 1.11.0. Use latest for the newest release at every start. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/pi-roam)
