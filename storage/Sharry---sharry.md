# Deploy Sharry on Railway

Self-hosted file sharing with links, passwords, and expiry

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sharry)

## About

Sharry is a self-hosted file sharing web app: upload files and get a shareable link back, with an optional password, a validity period, and a download limit — and alias pages that let anyone send files to you. One-click deploy creates a single Sharry service with a persistent volume and no companion database: accounts, shares, and file contents live in an embedded H2 database file on the volume. After deploy, sign in as `admin` with the generated password from your project's variables; registration is closed by design, so a public URL is not an open upload service.

Hosting Sharry on Railway keeps your shared files on your own volume instead of a third-party file host. The deployment is a single always-on JVM service: the wrapper maps Railway's injected `PORT` onto Sharry's bind port, derives the public base URL from Railway's domain on every boot, enables the fixed admin account with generated credentials, closes open registration, and caps the JVM heap at 512 MB. The only deploy-form fields are the two generated secrets.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| sharry | [INAPP-Mobile/sharry](https://github.com/INAPP-Mobile/sharry) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SERVER_SECRET` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/v2/open/info/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/sharry)
