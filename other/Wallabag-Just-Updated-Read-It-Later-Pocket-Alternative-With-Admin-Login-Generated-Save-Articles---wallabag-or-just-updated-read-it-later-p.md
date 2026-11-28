# Deploy Wallabag | (Just Updated) Read-It-Later, Pocket Alternative With Admin Login Generated, Save Articles on Railway

Wallabag self-hosted read-it-later, Pocket alternative with API, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wallabag-or-just-updated-read-it-later-p)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the database credentials, the application secret and the OAuth API client are generated, the app cannot start without them, and the default `wallabag` / `wallabag` login that upstream ships is replaced before the web server accepts its first request. Wallabag is a self-hosted read-it-later application, an open-source alternative to Pocket and Instapaper: save articles from a URL or a browser extension, tag and annotate them, and read them offline through the web interface, the mobile apps or the REST API.

This template runs two services: **wallabag**, the official Wallabag image (2.6.17) pinned by digest through a thin wrapper, with a volume at `/var/www/wallabag/data` that holds the site-credentials key and the downloaded article images; and **database**, a PostgreSQL 18 instance with a volume at `/var/lib/postgresql` that holds users, articles, tags, annotations and settings. One public domain serves the web interface and the API. nginx listens on Railway's injected `PORT` (8080), and `GET /api/info` answers 200 once the schema is installed.

**What the wrapper fixes.** Upstream installs a super-administrator named `wallabag` with the password `wallabag`, and it serves requests while that login still works. The wrapper keeps nginx down until the bootstrap has replaced that password with the generated `ADMIN_PASSWORD` and created the OAuth API client from `API_CLIENT_ID` and `API_CLIENT_SECRET`, so no request is served while the default login is valid. Public registration stays closed (`allowed_registration` is `false` in `/api/info`). Railway mounts volumes owned by root, so the wrapper creates the data layout and hands it to upstream's user, and it moves the article image directory onto the volume. It maps the service variables onto upstream's entrypoint, refuses to start without a 12-character admin password, a 32-character application secret and database credentials, and runs the schema migrations on every boot.

**Using it.** Open the domain and sign in as `wallabag` with `ADMIN_PASSWORD`. Create your own user in the settings if you want a different name, install the browser extension or the mobile app, and point it at the domain with the API client from `API_CLIENT_ID` (client id `1_` plus that value) and `API_CLIENT_SECRET`. Mail (password resets, confirmations) is off by default; add a `SYMFONY__ENV__MAILER_DSN` variable to enable it.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `wallabag` service)
- Private URL: `http://wallabag.railway.internal:8080`
- Credentials: the variables `ADMIN_PASSWORD`, `API_CLIENT_ID` and `API_CLIENT_SECRET` on the `wallabag` service (the admin user is `wallabag`, the OAuth client id is `1_` plus `API_CLIENT_ID`)
- Auth: `POST /oauth/v2/token` with `grant_type=password`, `client_id`, `client_secret`, `username` and `password` returns an `access_token`; send it as `Authorization: Bearer $TOKEN` on every `/api/` call
- Health: `GET /api/info` returns 200 without credentials
- Refusals: a write with no credential is refused, `write without key: 401`, and public sign-up is closed, `public signup: 404`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wallabag | `ghcr.io/bon5co/wallabag-railway:2.6.17@sha256:4c8397ea51d36bd09579cf90143c9d25773188aa06948f8239ed37b0c896e926` | Web service |
| database | `postgres:18-alpine@sha256:ff64c9e3bdf8e2120107d3559de8db314e8305f7e38c5105903c6295876738ff` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `APP_SECRET` | wallabag | (secret) |
| `POSTGRES_USER` | wallabag | (secret) |
| `ADMIN_PASSWORD` | wallabag | (secret) |
| `API_CLIENT_SECRET` | wallabag | (secret) |
| `POSTGRES_PASSWORD` | wallabag | (secret) |
| `WALLABAG_DB_PASSWORD` | wallabag | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Healthcheck:** `/api/info`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/wallabag/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/wallabag-or-just-updated-read-it-later-p)
