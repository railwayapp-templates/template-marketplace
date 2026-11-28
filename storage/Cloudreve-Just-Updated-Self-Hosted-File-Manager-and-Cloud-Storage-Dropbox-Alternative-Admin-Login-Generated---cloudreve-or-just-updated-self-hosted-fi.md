# Deploy Cloudreve | (Just Updated) Self-Hosted File Manager and Cloud Storage, Dropbox Alternative, Admin Login Generated on Railway

Cloudreve self-hosted file manager and cloud storage, admin login generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cloudreve-or-just-updated-self-hosted-fi)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator account is created at first boot with a generated password, public signup is closed, and the database and uploaded files live on a volume. Cloudreve is a self-hosted file manager and cloud storage with sharing links, WebDAV, remote download and many storage backends, a free alternative to Dropbox, Google Drive and Nextcloud files.

This template runs one service, **cloudreve**: the upstream Cloudreve v4.19.1 image, pinned by digest, through a thin wrapper, with a volume at `/cloudreve/data` that holds the SQLite database, the config and the uploaded files. One public domain serves the web app and the API. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /`.

**What the wrapper fixes.** Upstream Cloudreve makes the first account that registers the administrator and leaves public sign-up open, so on a public domain the first visitor to the sign-up page owns the instance. It also listens on a fixed port 5212 and ignores Railway's `PORT`, so a plain deploy never passes the edge healthcheck. The wrapper registers the administrator from the `ADMIN_PASSWORD` variable on a loopback-only instance before the public server ever binds a port, then starts Cloudreve on `PORT` with sign-up closed. It refuses to start if `ADMIN_PASSWORD` is empty or shorter than 6 characters, and it does the registration once: a marker file on the volume skips it on every later boot, so redeploys keep the same account. Read from the Cloudreve v4.19.1 source (the first registered user is elevated to the Admin group) and confirmed on the wrapper: the first account created is in the Admin group, and the same sign-up call from outside then answers code 40019 (feature not enabled). Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain and sign in as `admin@cloudreve.org` with `ADMIN_PASSWORD`. Everything the web app does is also the REST API under `/api/v4`: sign in at `POST /api/v4/session/token`, then send the returned access token in an `Authorization: Bearer` header. Cloudreve answers HTTP 200 for API results and reports the real status in the JSON `code` field (`0` is success, `401` login required, `40019` feature not enabled, `40080` wrong password). To use another administrator address, add an `ADMIN_EMAIL` variable before the first boot. For a custom domain add a `SITE_URL` variable. To reopen public sign-up set `CR_SETTING_register_enabled` to `1`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `cloudreve` service)
- Private URL: `http://cloudreve.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `cloudreve` service is the password of the administrator `admin@cloudreve.org` (the address is fixed unless you add an `ADMIN_EMAIL` variable)
- Auth: `POST /api/v4/session/token` with a JSON body of `email` and `password` returns `data.token.access_token`; send it as `Authorization: Bearer` on every call. Without it a write answers body code 401. Public sign-up is closed.
- Health: `GET /api/v4/site/ping` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cloudreve | `ghcr.io/bon5co/cloudreve-railway:4.19.1@sha256:eee5eeba5de3e91ca48c25c9c7640ede68bcaa65f8cf4d6144d300e1f54cfffe` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/cloudreve/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/cloudreve-or-just-updated-self-hosted-fi)
