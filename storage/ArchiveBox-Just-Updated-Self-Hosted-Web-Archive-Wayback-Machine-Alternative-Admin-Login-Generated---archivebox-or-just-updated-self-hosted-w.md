# Deploy ArchiveBox | (Just Updated) Self-Hosted Web Archive, Wayback Machine Alternative, Admin Login Generated on Railway

ArchiveBox self-hosted web archive, save pages offline, admin generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/archivebox-or-just-updated-self-hosted-w)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator account is created at first boot with a generated password, the API works from the first request, the snapshot index and public sign-up are closed, and the archive lives on a volume. ArchiveBox is a self-hosted web archive that saves pages as HTML, PDF, screenshot, WARC and media, with full-text search, a web UI and a REST API, a free alternative to the Wayback Machine, Pocket and Pinboard archiving.

This template runs one service, **archivebox**: the upstream ArchiveBox v0.9.77 image, pinned by digest, through a thin wrapper, with a volume at `/data` that holds the SQLite index, every archived page and the logs. One public domain serves the web UI and the REST API. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /health/`.

**What the wrapper fixes.** Upstream ArchiveBox runs in security mode `auto`, which on a one-domain host such as Railway switches on subdomain routing and then answers every write, the API-token request and the whole REST API with `403 control plane disabled on this host`. It also publishes the snapshot index to anonymous visitors (`PUBLIC_INDEX=True`), generates a new `SECRET_KEY` on every start so every sign-in is dropped on a redeploy, and listens on a fixed port 5797 instead of Railway's `PORT`. The wrapper pins `SERVER_SECURITY_MODE=safe-onedomain-nojsreplay` (one domain, control plane on, archived JavaScript neutered), closes the public index and public add, reads the administrator password and the secret key from variables, derives `BASE_URL` from the Railway domain, and listens on `PORT`. It refuses to start if `ADMIN_PASSWORD` is shorter than 8 characters or `SECRET_KEY` is empty. Upstream's own entrypoint is kept, so the root-owned Railway volume is repaired and the app runs as an unprivileged user. Read from the ArchiveBox v0.9.77 source and reproduced on the wrapper: in `auto` mode the same API call from a one-domain host answers 403, and in the pinned mode the signed-in call returns 200. Not reproduced on a Railway control of the incumbent listing.

**Using it.** Open the domain and sign in as `admin` with `ADMIN_PASSWORD`. Everything the API does is under `/api/v1` (OpenAPI at `/api/v1/docs`): `POST /api/v1/auth/get_api_token` with a JSON body of `username` and `password` returns a token that lasts 30 days, sent as the `X-ArchiveBox-API-Key` header (or as a Bearer token). `POST /api/v1/cli/add` with `{"urls": [...]}` queues pages for archiving, and `GET /api/v1/core/snapshots` lists them. To publish the snapshot list to anyone set `PUBLIC_INDEX` to `True`. For a custom domain add a `BASE_URL` variable such as `https://archive.example.com`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `archivebox` service)
- Private URL: `http://archivebox.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `archivebox` service is the password of the administrator `admin`; `SECRET_KEY` signs web sessions and is never sent by a client
- Auth: `POST /api/v1/auth/get_api_token` with a JSON body of `username` and `password` returns `token`; send it as the `X-ArchiveBox-API-Key` header on every API call. Without it a write answers 401. Public sign-up is closed and the snapshot index needs a login.
- Health: `GET /health/` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| archivebox | `ghcr.io/bon5co/archivebox-railway:0.9.77@sha256:931ea9e2cabd8c39270f8b94dd35a1e1c7948bde212213cf3f49d7b51951f609` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET_KEY` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/archivebox-or-just-updated-self-hosted-w)
