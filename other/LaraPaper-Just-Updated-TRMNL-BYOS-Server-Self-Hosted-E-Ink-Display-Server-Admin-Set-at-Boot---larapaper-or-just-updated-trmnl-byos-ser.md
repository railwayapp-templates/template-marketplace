# Deploy LaraPaper | (Just Updated) TRMNL BYOS Server, Self-Hosted E-Ink Display Server, Admin Set at Boot on Railway

LaraPaper self-hosted TRMNL BYOS server for e-ink displays, login ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/larapaper-or-just-updated-trmnl-byos-ser)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the app key, the admin password and the API token are all generated, and the first admin is created at boot from variables, so nobody opens a registration page first. LaraPaper is a self-hosted server for TRMNL e-ink displays (bring your own server): it hosts screens, playlists and plugins, and your TRMNL devices fetch their next image from it.

This template runs one service, **larapaper** (Laravel with nginx and PHP-FPM), with its SQLite database and the generated screen images on one volume mounted at `/data`. There is no separate database service to run.

**Registration is closed before the first request.** Upstream leaves the first-account registration open to whoever reaches the URL first, and ships one application key inside its image. This template's image takes `APP_KEY` from a generated secret, creates the first admin from `ADMIN_EMAIL` (`admin@` plus the service domain) and `ADMIN_PASSWORD`, and creates an API token from `API_TOKEN`, all at boot. After that the `/register` page answers `404`. Change the email or password in the app and the new values stay; the variables only matter on an empty database.

**What persists.** The database and generated screens live on the volume at `/data`. Redeploys keep users, devices, playlists, plugins and the API token, and the application key is a stable variable, so existing sessions and encrypted settings keep working.

**Pointing a TRMNL device at it.** In the device's setup, set the custom server to the public URL of the `larapaper` service, then add the device in the web interface (sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`).

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `larapaper` service)
- Private URL: `http://larapaper.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` (web sign-in) and `API_TOKEN` (REST API), set on the `larapaper` service
- Auth: send `Authorization: Bearer` followed by the `API_TOKEN` value and `Accept: application/json`; without a valid token every `/api` user endpoint answers `401`
- Health: `GET /healthcheck` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| larapaper | `ghcr.io/bon5co/larapaper-railway:0.46.0@sha256:4c4a0fbe74d4448d139478ac818183e491191a92a37def410aa2a095c1f021be` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_TOKEN` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/larapaper-or-just-updated-trmnl-byos-ser)
