# Deploy Tronbyt Server | (Just Updated) Self-Hosted Tidbyt Alternative For Tronbyt Displays And Apps on Railway

Tronbyt Server: self-hosted Tidbyt alternative, admin account seeded

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tronbyt-server-or-just-updated-tidbyt-sm)

## About

Tronbyt Server is a self-hosted Tidbyt alternative: the server for Tronbyt and Tidbyt smart displays that renders the apps, holds the schedule and serves each display its next frame. This template runs Tronbyt Server as one service on a persistent volume, and the instance already belongs to you the first time its public URL answers a request: the admin account is created from a generated credential before the public port is served.

Tronbyt ships as a single static Go binary with an embedded Pixlet renderer and a SQLite database, so hosting it comes down to two things: keeping the database and the rendered frames on storage that survives a redeploy, and making sure nobody else claims the account system before you do.

Both are handled here. The volume mounts at `/app/data`, where the SQLite database, the community apps checkout and the per-device WebP frames live. The image is `ghcr.io/bon5co/tronbyt-railway`, built from the Tronbyt Server 2 line (the newest major upstream publishes) and rebuilt weekly, so patch releases arrive on a redeploy without a template change. Its entrypoint registers the `admin` account against a loopback-only server before the public port is ever served, so the window where a stranger could register first does not exist. The same credential is re-applied from the environment on every boot, which gives you a way back in if you lose it, since upstream exposes no password reset in the UI.

A healthcheck on `/health` keeps Railway from routing traffic during first boot, when the server clones roughly 200 MB of community apps into the volume.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `tronbyt` service)
- Private URL: `http://tronbyt.railway.internal:8080`
- Credentials: the variable `TRONBYT_ADMIN_SECRET` is the password of the account `admin`; an API key for `/v0` is set by that account (the snippet sets one)
- Auth: the web UI uses the `admin` login form at `/auth/login`; the REST API at `/v0` takes `Authorization: Bearer API_KEY` and answers `401` without it
- Health: `GET /health` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tronbyt | `ghcr.io/bon5co/tronbyt-railway:2` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TRONBYT_ADMIN_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/tronbyt-server-or-just-updated-tidbyt-sm)
