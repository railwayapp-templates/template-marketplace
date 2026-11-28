# Deploy Audiobookshelf | (Just Updated) Audiobook and Podcast Server, Root Login Generated, Data Survives Redeploys on Railway

Audiobookshelf audiobook and podcast server, admin login, data kept

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/audiobookshelf-or-just-updated-audiobook)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the root login is generated, the two libraries are created, data sits on a volume, and the server is never reachable before its root user exists. Audiobookshelf is the open-source audiobook and podcast server: stream and download audiobooks, subscribe to podcasts, track progress across devices, and use the REST API or the Android and iOS apps.

This template runs one service, **audiobookshelf** (the upstream image, with a volume at `/data` holding the database, metadata cache and both library folders), so books, podcasts, users, listening progress and settings survive redeploys.

**Upstream starts open, this template does not.** A fresh Audiobookshelf answers `POST /init` from anyone until a root user exists, so whoever reaches a new domain first becomes root. The wrapper starts the server on 127.0.0.1 only, creates the `root` user from `ADMIN_PASSWORD`, creates an Audiobooks library (`/data/audiobooks`) and a Podcasts library (`/data/podcasts`), then starts the public listener on Railway's `PORT`. The container refuses to start if `ADMIN_PASSWORD` is empty, shorter than 12 characters, or the volume already holds a root user with another password. Railway allows one volume per service, so config, metadata and library folders all live under `/data`.

**Using it.** Open `https://YOUR_DOMAIN`, sign in as `root` with `ADMIN_PASSWORD`, then upload audiobooks from the web UI into the Audiobooks library or add podcasts by RSS feed. Add listener accounts under Settings, Users. Mobile apps connect to the same URL with the same login. Upstream is Audiobookshelf 2.37.2.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `audiobookshelf` service)
- Private URL: `http://audiobookshelf.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `audiobookshelf` service; the user name is `root`
- Auth: `POST /login` with JSON `{"username":"root","password":"$ADMIN_PASSWORD"}` returns the user with a `token`; send it as `Authorization: Bearer TOKEN` on every `/api` call. A wrong password answers `401`; `/api` without a token or with a bad one answers `401`. Registration is closed: `POST /api/users` without a token answers `401`, and a second `POST /init` is refused (`500`, no second root is created).
- Health: `GET /healthcheck` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| audiobookshelf | `ghcr.io/bon5co/audiobookshelf-railway:2.37.2@sha256:4fbba472c5b45a80e7c7f230621091bce22c34ccbde86d96224cf04e3e7eb3a7` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/audiobookshelf-or-just-updated-audiobook)
