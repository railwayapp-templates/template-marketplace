# Deploy Runlight on Railway

Cookieless, open-source web analytics; no consent banner required.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/runlight)

## About

Runlight is free, open-source, privacy-friendly web analytics. It counts visitors without cookies and without storing IP addresses, so there is no consent banner to show. Your numbers stay in your own database, the dashboard is served from your own domain, and the tracking script is under 2 KB gzipped. One Runlight server can track any number of sites from a single dashboard.

The standalone Runlight server is a single Node.js service that keeps its data in SQLite on a persistent volume. This template runs the official `ghcr.io/runlightsh/runlight` image with a volume mounted at `/data`, sets the public Railway domain as the server's address, and generates the signing secret at deploy time. There's no database to provision and no config file to edit.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| runlight | `ghcr.io/runlightsh/runlight:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the server listens on |
| `TRUST_PROXY` | x-real-ip | Reads visitor IPs from Railway’s edge header |
| `RUNLIGHT_GEO` | country | Location data: country, city or off |
| `RUNLIGHT_URL` | - | Public URL of the server |
| `RUNLIGHT_SECRET` | (secret) | Signs sign-ins and encrypts saved keys |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/runlight)
