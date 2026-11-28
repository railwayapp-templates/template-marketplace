# Deploy Navidrome | (Just Updated) Self-Hosted Music Streaming Server, Subsonic API, Spotify Alternative, Admin Login Generated on Railway

Navidrome self-hosted music streaming server, Subsonic API, admin generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/navidrome-or-just-updated-self-hosted-mu)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator account is created at first boot with a generated password, nobody can claim the instance first, and the database and the music library live on a volume. Navidrome is a self-hosted music streaming server that speaks the Subsonic and OpenSubsonic APIs, a self-hosted alternative to Spotify, Plex and Jellyfin for your own music, streamed to any Subsonic client app.

This template runs one service, **navidrome**: the upstream Navidrome v0.64.2 image, pinned by digest, through a thin wrapper, with a volume at `/data` that holds the database, the cache and the music library at `/data/music`. One public domain serves the web player, the native REST API and the Subsonic API. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /ping`.

**What the wrapper fixes.** Upstream Navidrome shows a create-administrator page and, while no user exists, accepts an anonymous `POST /auth/createAdmin` that makes the caller the administrator, so on a public domain the first visitor owns the instance and its library. It also listens on port 4533 baked into the image and ignores Railway's `PORT`, and it keeps data and music on two volumes where Railway allows one per service. The wrapper refuses to start if `ADMIN_PASSWORD` is empty or shorter than 8 characters, has upstream seed the administrator `admin` from it on the first boot before the server accepts a request, so the first-user route is gone from then on, listens on `PORT`, and puts the music library under the one volume. Measured on an unmodified `deluan/navidrome:0.64.2` run locally: an anonymous `POST /auth/createAdmin` answered 200 with `isAdmin` true. On the wrapper the same call answers 403 `Cannot create another first admin`. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain and sign in as `admin` with `ADMIN_PASSWORD`. Put music in `/data/music` (for example with `railway ssh`, or set a `MUSIC_ARCHIVE_URL` variable to a `.zip`, `.tar`, `.tar.gz` or `.tgz` link and the first boot unpacks it into an empty library); Navidrome scans it and the albums appear. Point any Subsonic client (DSub, Symfonium, Amperfy, Feishin, Supersonic) at the domain with the same username and password. `ADMIN_PASSWORD` is read at the first boot only; change the password in the web player afterwards, and redeploys keep the same account. Upstream's first-boot message prints the generated password once in the deploy log, which only you can read.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `navidrome` service)
- Private URL: `http://navidrome.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `navidrome` service is the password of the administrator `admin`
- Auth: `POST /auth/login` with a JSON body of `username` and `password` returns `token`; send it as the header `X-ND-Authorization` with the value `Bearer` plus a space plus the token on every `/api` call. The Subsonic API at `/rest` takes `u`, `p`, `v`, `c` and `f` query parameters with the same login. Without the token a write answers 401. Public sign-up is closed.
- Health: `GET /ping` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| navidrome | `ghcr.io/bon5co/navidrome-railway:0.64.2@sha256:b18d5e18c0cd35482fce6328342aa105b2fed06e45a259bd006885178cd69893` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/navidrome-or-just-updated-self-hosted-mu)
