# Deploy Verdaccio on Railway

Private npm registry with npmjs proxy cache and closed signup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/verdaccio-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/verdaccio-2?utm_campaign=verdaccio)

![Verdaccio web UI](https://raw.githubusercontent.com/INAPP-Mobile/verdaccio/main/assets/verdaccio-screenshot.jpg)

Verdaccio is a lightweight private npm proxy registry (18k+ GitHub stars, MIT). Publish your own private packages, and proxy + cache npmjs.org so installs keep working through your own registry. One click deploys it as a single service with a generated admin password, registration closed, and authenticated-only read/publish.

This template wraps the official upstream image (`verdaccio/verdaccio` v7.2.0), pinned by digest. The stock image runs as a non-root user that cannot write Railway's root-owned volume, and its default config lets anyone register and publish — this wrapper runs as root, generates the config from environment variables on every boot, seeds one admin account, and closes registration.

What gets deployed:

- **Verdaccio** — single Node service, image pinned by digest, volume at `/data` (packages, npmjs cache, user file)
- **One generated form field** — the admin password (`ADMIN_PASSWORD`, username `admin`)
- **Closed by default** — registration disabled, read and publish require authentication
- **Boot-derived wiring** — Railway's injected `$PORT` is honored and the public URL is derived from `RAILWAY_PUBLIC_DOMAIN` on every boot, so tarball URLs match your domain

Log in with `npm login --auth-type=legacy --registry https://your-domain.up.railway.app/` (username `admin`), then publish and install through your registry. For CI, copy the `_authToken` for your registry host from `~/.npmrc` into a CI secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| verdaccio | [INAPP-Mobile/verdaccio](https://github.com/INAPP-Mobile/verdaccio) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/verdaccio-2)
