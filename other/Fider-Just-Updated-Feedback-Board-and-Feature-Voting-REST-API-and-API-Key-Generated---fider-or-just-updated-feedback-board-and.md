# Deploy Fider | (Just Updated) Feedback Board and Feature Voting, REST API and API Key Generated on Railway

Fider feedback board and feature voting app with REST API, key preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fider-or-just-updated-feedback-board-and)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the session secret and a REST API key are generated, the board and its administrator are created at first boot, public sign-up is closed, and the database sits on a volume. Fider is the open-source, self-hosted feedback board where users post ideas and vote on them, with a REST API.

This template runs two services: **postgres**, PostgreSQL 17 on a volume at `/var/lib/postgresql`, and **fider**, the upstream Fider 0.40.0 image (pinned by digest) through a thin wrapper. Fider keeps posts, votes, users and uploaded images in PostgreSQL, so the volume holds everything and survives redeploys. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /_health`.

**What the wrapper fixes.** A fresh upstream Fider has no board: the first visitor to the public URL is sent to `/signup` and becomes its owner, and the REST API accepts only a personal API key that a signed-in user generates in the web interface, after an e-mail sign-in link. The wrapper creates the board and an administrator before the server listens, seeds the administrator's API key from the generated variable `FIDER_API_KEY`, and sets `SIGNUP_DISABLED=true` so `/signup` and board creation answer 404. It also bakes the SMTP host and no-reply address Fider refuses to start without, so the deploy form stays empty.

**Using it.** Call the API with `Authorization: Bearer $FIDER_API_KEY`. The key belongs to the administrator `admin@fider.invalid`. Fider has no passwords: people sign in with an e-mail link or an OAuth provider, so to let people sign in by e-mail add `EMAIL_SMTP_HOST`, `EMAIL_SMTP_PORT`, `EMAIL_SMTP_USERNAME`, `EMAIL_SMTP_PASSWORD` and `EMAIL_NOREPLY` to the fider service. To make the administrator your own address, add `FIDER_ADMIN_EMAIL` before the first deploy (it is also applied on later boots). Keep `JWT_SECRET` stable: changing it signs everyone out.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `fider` service)
- Private URL: `http://fider.railway.internal:8080`
- Credentials: the variable `FIDER_API_KEY` on the `fider` service is the administrator's REST API key; `JWT_SECRET` signs sessions and is not a login; `POSTGRES_PASSWORD` on the `postgres` service is the database password
- Auth: send `Authorization: Bearer $FIDER_API_KEY` on every API call. A write with no key answers 401 and a write with a wrong key answers 400. Public sign-up is closed: board creation answers 404.
- Health: `GET /_health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fider | `ghcr.io/bon5co/fider-railway:0.40.0@sha256:e450d822e5b2477b730e63cbc9bcb0e2937cc3ddf65b713e8da10e10dfa5eb46` | Web service |
| postgres | `postgres:17.10-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `JWT_SECRET` | fider | (secret) |
| `FIDER_API_KEY` | fider | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/_health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/fider-or-just-updated-feedback-board-and)
