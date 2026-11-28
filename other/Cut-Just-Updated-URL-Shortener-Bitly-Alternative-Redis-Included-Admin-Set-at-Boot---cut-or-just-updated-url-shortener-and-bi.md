# Deploy Cut | (Just Updated) URL Shortener & Bitly Alternative, Redis Included, Admin Set at Boot on Railway

Cut self-hosted URL shortener with Redis, Bitly alternative, admin API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cut-or-just-updated-url-shortener-and-bi)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator password is generated at deploy time, the Redis that stores the links is included and password-protected, and every write answers `401` until a session cookie from a normal sign-in is sent. Cut is a small open-source self-hosted URL shortener, a Bitly alternative: create short links with custom or random slugs, redirect them, count clicks and manage everything from an admin page.

This template runs two services: **cut** (the shortener and its admin page behind one public domain) and **redis** (the link store, with a volume mounted at `/data` and append-only persistence on). Links, click counts and login rate-limit counters live in Redis, so they survive redeploys of either service.

**Locked from boot.** Stock Cut redirects an unauthenticated write to the login page with a `302`, which an API client reads as success, and starts with whatever admin password it is given, including none. This template's image answers `401` on `POST /admin/links`, on the edit route and on the delete route when there is no session, refuses to start with an `ADMIN_PASSWORD` shorter than 12 characters, and the generated one is 32 alphanumerics. Sign-in attempts are rate limited per client IP by upstream (2 per minute, 5 per hour, 10 per day), so an agent should sign in once per run.

**Redirects.** A short link is `https://YOUR_DOMAIN/SLUG` and answers `302` to the target. Point a custom domain at the cut service to use your own short domain.

**Using the web interface.** Open `/admin` on the public URL and sign in with the `ADMIN_PASSWORD` value from the cut service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `cut` service)
- Private URL: `http://cut.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `cut` service (there is no username)
- Auth: sign in with `POST /admin/login` (form field `password`); a correct password answers `302` and sets an `auth` cookie to send on every `/admin/*` write, a wrong one answers `302` with no cookie, and a write without the cookie answers `401`
- Health: `GET /` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8.2.1` | Database |
| cut | `ghcr.io/bon5co/cut-railway:0.1.0@sha256:e91ccf28ae59217f574aca29c9642c2f443481a447366cf2421c20e6f3fb0e67` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `ADMIN_PASSWORD` | cut | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --maxmemory-policy noeviction'`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/cut-or-just-updated-url-shortener-and-bi)
