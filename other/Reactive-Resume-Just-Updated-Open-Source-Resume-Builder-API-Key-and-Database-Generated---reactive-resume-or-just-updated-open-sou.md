# Deploy Reactive Resume | (Just Updated) Open Source Resume Builder, API Key and Database Generated on Railway

Reactive Resume open source resume builder, CV maker with REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/reactive-resume-or-just-updated-open-sou)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the PostgreSQL password, the session secret, an administrator password and an API key are generated, the app URL is derived from the deploy's own domain, public sign-up is closed, and both the database and the uploads sit on volumes. Reactive Resume is the open-source resume builder: write, style and export a CV as PDF from a browser, with templates, sharing links and a REST API, a free alternative to hosted resume builders.

This template runs two services: **reactive-resume**, the upstream Reactive Resume 6.1.1 image (pinned by digest) through a thin wrapper, with a volume at `/app/data` for uploads, and **postgres** (PostgreSQL 17) with its volume at `/var/lib/postgresql`. One public domain serves the web app and the API. The listener is on Railway's injected `PORT`, and the healthcheck is `GET /api/health`.

**What the wrapper fixes.** A fresh upstream Reactive Resume needs `APP_URL` written by hand to match the public URL, leaves account registration open to the first visitor, and creates an API key only through the web UI after someone has signed up and logged in. Railway also mounts the uploads volume owned by root, which the app user cannot write. The wrapper derives `APP_URL` from `RAILWAY_PUBLIC_DOMAIN`, hands the volume to the app user, starts with sign-up and guest login switched off, waits for the app to apply its own migrations and then creates the administrator and an API key from the `ADMIN_PASSWORD` and `API_KEY` variables, so nothing has to be clicked.

**Using it.** The API key drives the instance over REST: list, create, read, update and delete resumes under `/api/openapi`, with the key in the `x-api-key` header. The browser works too: sign in as `admin@example.com` with `ADMIN_PASSWORD`. Because sign-up is closed, this one account is the only way in; set `FLAG_DISABLE_SIGNUPS=false` on the reactive-resume service to let people register. The administrator account is created once, so changing `ADMIN_PASSWORD` later does not change an existing password; changing `API_KEY` and redeploying replaces the stored key. Keep `AUTH_SECRET` stable: changing it signs every user out.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `reactive-resume` service); the API is under `/api/openapi`
- Private URL: `http://reactive-resume.railway.internal:8080`; PostgreSQL at `postgres.railway.internal:5432`
- Credentials: the variable `API_KEY` on the `reactive-resume` service is the API key; `ADMIN_PASSWORD` is the password of the administrator `admin@example.com` for the web login; `AUTH_SECRET` signs sessions and is not a login; `DATABASE_URL` points at the `postgres` service
- Auth: send `x-api-key: API_KEY` on every `/api/openapi/*` call. A write with no key answers 401, a write with a wrong key answers 401, and public sign-up answers 403 for anonymous account creation and is refused for email sign-up (`EMAIL_PASSWORD_SIGN_UP_DISABLED`).
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| reactive-resume | `ghcr.io/bon5co/reactive-resume-railway:6.1.1@sha256:102d5cafc64273bf73e98971c496696de8054fd5cb909743afa4fa2a2c0d4ab8` | Web service |
| postgres | `postgres:17.10-trixie` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `API_KEY` | reactive-resume | (secret) |
| `AUTH_SECRET` | reactive-resume | (secret) |
| `ADMIN_PASSWORD` | reactive-resume | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/reactive-resume-or-just-updated-open-sou)
