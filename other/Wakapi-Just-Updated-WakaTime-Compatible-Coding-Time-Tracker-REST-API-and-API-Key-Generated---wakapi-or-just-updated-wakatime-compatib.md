# Deploy Wakapi | (Just Updated) WakaTime-Compatible Coding Time Tracker, REST API and API Key Generated on Railway

Wakapi WakaTime-compatible coding time tracker with REST API, key preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wakapi-or-just-updated-wakatime-compatib)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator password, the password salt and a REST API key are generated, the administrator is created at first boot, public sign-up is closed, and the SQLite database sits on a volume. Wakapi is the open-source, self-hosted, WakaTime-compatible backend for coding time tracking: editors send heartbeats to its REST API and it reports time per project, language and editor.

This template runs one service, **wakapi**, the upstream Wakapi 2.18.2 image (pinned by digest) through a thin wrapper, with a volume at `/data` that holds the SQLite database (users, API keys, heartbeats), so everything survives redeploys. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /api/health`.

**What the wrapper fixes.** A fresh upstream Wakapi has no users and open registration: the first visitor to the public URL registers and becomes the administrator, and the REST API accepts only a per-user API key that is created at registration and shown after sign-in. The upstream image is distroless, so it cannot script any of that. The wrapper creates the administrator before the server listens on the public port, seeds the administrator's API key from the generated variable `WAKAPI_API_KEY`, and sets `WAKAPI_ALLOW_SIGNUP=false` so `/signup` answers 403.

**Using it.** Point a WakaTime plugin at `https://DOMAIN/api` with the key from `WAKAPI_API_KEY` (or call the REST API directly). Sign in to the web interface as `admin` with `WAKAPI_ADMIN_PASSWORD`. Keep `WAKAPI_PASSWORD_SALT` stable: changing it locks every password out. To rotate the API key, change `WAKAPI_API_KEY` and redeploy. To add real users, set `WAKAPI_ALLOW_SIGNUP=true` on the wakapi service by hand.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `wakapi` service)
- Private URL: `http://wakapi.railway.internal:8080`
- Credentials: the variable `WAKAPI_API_KEY` on the `wakapi` service is the administrator's REST API key; `WAKAPI_ADMIN_PASSWORD` is the web login of the user `admin`; `WAKAPI_PASSWORD_SALT` hashes passwords and is not a login
- Auth: send `Authorization: Bearer BASE64_OF_WAKAPI_API_KEY` on every API call (Wakapi decodes the token as base64, as WakaTime clients send it). A write with no key answers 401, a write with a wrong key answers 401, and public sign-up answers 403.
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wakapi | `ghcr.io/bon5co/wakapi-railway:2.18.2@sha256:6bc7d80904ef7aa5f6b38f83024b68a912b4f42de9c68b925accc908c7660eab` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `WAKAPI_API_KEY` | (secret) |
| `WAKAPI_PASSWORD_SALT` | (secret) |
| `WAKAPI_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/wakapi-or-just-updated-wakatime-compatib)
