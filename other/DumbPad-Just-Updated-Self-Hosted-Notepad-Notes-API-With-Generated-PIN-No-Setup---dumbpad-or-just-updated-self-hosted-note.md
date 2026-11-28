# Deploy DumbPad | (Just Updated) Self-Hosted Notepad, Notes API With Generated PIN, No Setup on Railway

DumbPad self-hosted notepad app, REST API, PIN login, file storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dumbpad-or-just-updated-self-hosted-note)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: a 10 digit PIN is generated, the notepad is locked behind it from the first request, and the REST API takes that PIN as a cookie. DumbPad is a self-hosted notepad: multiple notepads, auto-save, markdown, full-text search, notes kept as plain text files.

This template runs one service, **dumbpad** (a single Node process serving the web app and the REST API), with every note on one volume mounted at `/app/data`. There is no separate database service to run.

**Locked from boot.** A stock DumbPad serves every note to anyone with the URL when its PIN variable is unset or malformed, counts failed PIN attempts per socket address (behind Railway's edge that is one address for all visitors, so one stranger's five wrong guesses lock the owner out), and cannot write a root-owned volume. This template's image refuses to start without a valid PIN, counts attempts per real client address, sets `BASE_URL` from the Railway domain and fixes the volume permissions.

**What persists.** Notepads and notes live on the volume at `/app/data`.

**Using the web interface.** Open the public URL and enter the `DUMBPAD_PIN` value from the service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `dumbpad` service)
- Private URL: `http://dumbpad.railway.internal:8080`
- Credentials: the variable `DUMBPAD_PIN` on the `dumbpad` service (10 digits)
- Auth: send the header `Cookie: dumbpad_auth=DUMBPAD_PIN_VALUE` (the value of the `DUMBPAD_PIN` variable) on every `/api` request, or `POST /api/verify-pin` with `{"pin":"..."}` over https and reuse the cookie it sets; without the cookie the API answers `401`
- Health: `GET /health` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dumbpad | `ghcr.io/bon5co/dumbpad-railway:1.0.5@sha256:45058e25889708b2b53c6fdc98f92a52f7aec9ebdb7eb63a7478b0fd6b93d27f` | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/dumbpad-or-just-updated-self-hosted-note)
