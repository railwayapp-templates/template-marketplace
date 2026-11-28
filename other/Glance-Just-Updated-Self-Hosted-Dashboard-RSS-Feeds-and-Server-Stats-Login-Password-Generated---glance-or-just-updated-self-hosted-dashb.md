# Deploy Glance | (Just Updated) Self-Hosted Dashboard, RSS Feeds and Server Stats, Login Password Generated on Railway

Glance self-hosted dashboard, RSS feeds and server stats behind a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/glance-or-just-updated-self-hosted-dashb)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the login password is generated, the whole dashboard sits behind that login, and the config lives on a volume. Glance is a self-hosted dashboard that puts RSS feeds, release trackers, Hacker News and Lobsters, server stats, bookmarks and a calendar on one fast page, a free alternative to a hosted start page.

This template runs one service, **glance**: the upstream Glance v0.8.8 image, pinned by digest, through a thin wrapper, with a volume at `/app/config` that holds the dashboard config (`glance.yml`) and the session secret. One public domain serves the dashboard. The listener is on Railway's injected `PORT`, and the healthcheck is `GET /api/healthz`.

**What the wrapper fixes.** Upstream Glance has no login unless you write one into the config, so a plain deploy shows its dashboard to anyone who finds the domain. The wrapper writes a default config on first boot that puts every page behind a login: user `admin`, password from the `ADMIN_PASSWORD` variable. It keeps the session secret on the volume so logins survive a redeploy, trusts Railway's proxy headers, and refuses to start if `ADMIN_PASSWORD` is empty.

**Using it.** Open the domain and sign in as `admin` with `ADMIN_PASSWORD`. To change the dashboard, edit `/app/config/glance.yml` on the volume, or set a `GLANCE_CONFIG` variable holding a complete Glance YAML config: it replaces the file at every boot and can read `${PORT}`, `${GLANCE_SECRET_KEY}` and `${ADMIN_PASSWORD}`. The default config is written once; changing `ADMIN_PASSWORD` later changes the login, because the config reads it at every start. Glance limits failed logins to 5 per 5 minutes per client address.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `glance` service)
- Private URL: `http://glance.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `glance` service is the password of the user `admin`
- Auth: `POST /api/authenticate` with a JSON body `{"username":"admin","password":"ADMIN_PASSWORD value"}` and `Content-Type: application/json` answers 200 and sets the `session_token` cookie; send the cookie on every other call. Without it, pages redirect to the login (303) and `/api/pages/PAGE/content/` answers 401. Glance has no write API and no sign-up.
- Health: `GET /api/healthz` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| glance | `ghcr.io/bon5co/glance-railway:0.8.8@sha256:0b959c94da4decbc4f54760706cf18db4fc810689e6edaf9b6d4c8c7951dc01b` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/glance-or-just-updated-self-hosted-dashb)
