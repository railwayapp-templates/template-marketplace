# Deploy Budibase | (Just Updated) Low-Code Internal Tools Builder With REST API, Admin Password Generated on Railway

Budibase low-code platform for internal tools, forms and automations

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/budibase-or-just-updated-low-code-intern)

## About

**Built for an LLM agent to deploy and use.** The deploy form has one generated field and nothing to fill in: the administrator password is generated, the first administrator is created at boot, the platform secrets are minted once on the volume, and applications, data and files survive redeploys. Budibase is an open-source, self-hosted low-code platform for building internal tools, forms, portals and automations on top of SQL databases, REST APIs and its own built-in database, with a public REST API.

This template runs one service, **budibase**, on one public domain with a volume at `/data`. It is the upstream all-in-one image: nginx, the app server, the worker, CouchDB, Redis, MinIO and the LiteLLM AI gateway with its own PostgreSQL run inside the container, so there is nothing else to wire. Apps, users, files and settings are stored on the volume. Budibase uses about 2.2 GiB of memory at rest, so choose a plan with at least 4 GB.

**No sign-up race, no default login.** Upstream's single image is usually deployed and then claimed by whoever opens the page first. This template creates the administrator `admin@example.com` at boot from the generated `BB_ADMIN_USER_PASSWORD` (32 characters), so the instance is never reachable unclaimed. The wrapper refuses to start without a password. The healthcheck is `/health`, which answers 200 only once the worker is running.

**What the wrapper fixes for Railway.** nginx is moved onto Railway's injected `PORT` (upstream listens on 80, so the healthcheck and the edge never reach it). `AWS_REGION` is set, because without it the app server crashes with `Region is missing` the first time an application is created, and every request until it restarts is a 502. The platform URL is derived from the public domain, so links in invitation and reset emails use `https`. Upstream is Budibase 4.0.0, pinned by digest. The free plan allows 2 applications; a license key lifts that.

**Using it.** Sign in at `https://YOUR_DOMAIN/` as `admin@example.com` with `BB_ADMIN_USER_PASSWORD`. To send email, add SMTP settings under Settings, Email in the builder. External databases (PostgreSQL, MySQL, MongoDB and others) are added as data sources from inside an app.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `budibase` service; the public REST API is under `/api/public/v1`)
- Private URL: `http://budibase.railway.internal:8080`
- Credentials: the variable `BB_ADMIN_USER_PASSWORD` on the `budibase` service, for the fixed email `admin@example.com` (the email is not a template variable)
- Auth: sign in with `POST /api/global/auth/default/login` (JSON `username` and `password`, returns a session cookie), then `POST /api/global/self/api_key` with that cookie returns an `apiKey`, which the public API takes in the `x-budibase-api-key` header (each call mints a new key and invalidates the previous one). A write with no session answers `401`, a write with a wrong key answers `401`; the public API with no key header at all answers `400`.
- Health: `GET /health` returns 200 once the worker is up (a few minutes on the first boot, while CouchDB, MinIO and the app server start)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| budibase | `ghcr.io/bon5co/budibase-railway:4.0.0@sha256:aa8011da2b8934471573242499477b096869636d8662c37cce2bd2f88697f573` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BB_ADMIN_USER_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/budibase-or-just-updated-low-code-intern)
