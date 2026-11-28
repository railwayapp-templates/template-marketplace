# Deploy Hoppscotch | (Just Updated) Open Source Postman Alternative, API Token and Database Generated on Railway

Hoppscotch open source Postman alternative, REST and GraphQL API client

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hoppscotch-or-just-updated-open-source-p)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the PostgreSQL password, the encryption key and an infra API token are generated, every URL is derived from the deploy's own domain, an administrator is created at first boot, onboarding is closed, and the database sits on a volume. Hoppscotch is the open-source API development platform: a web client for REST, GraphQL, WebSocket, SSE and MQTT requests with collections, environments and team workspaces, an open source alternative to Postman.

This template runs two services: **hoppscotch**, the upstream Hoppscotch 2026.10.1 all-in-one image (pinned by digest) through a thin wrapper, and **postgres** (PostgreSQL 17) with its volume at `/var/lib/postgresql`. The wrapper also mounts a volume at `/data` for the web app's signing key. One public domain serves the web app (`/`), the admin dashboard (`/admin`) and the backend API (`/backend`). The listener is on Railway's injected `PORT`, and the healthcheck is `GET /backend/ping`.

**What the wrapper fixes.** A fresh upstream Hoppscotch needs about ten `VITE_*` URLs and an origin allow-list written by hand, needs its migrations run as a separate step, stops itself once after its first start, and leaves the onboarding endpoint open: the first visitor to `/backend/v1/onboarding/config` chooses the sign-in providers. The wrapper derives the URLs from `RAILWAY_PUBLIC_DOMAIN`, applies the migrations, lets the first start finish before the real one, writes the sign-in provider setting so onboarding answers `400`, and seeds an administrator and an infra token taken from `HOPPSCOTCH_INFRA_TOKEN`.

**Using it.** The infra token drives the instance over REST: list and manage users, invite users, change admin status. Browser sign-in is not enabled by this template: Hoppscotch signs in with an emailed magic link (SMTP) or Google, GitHub or Microsoft OAuth, and both need outside credentials a template cannot generate, so until you configure one (see the self-host documentation linked below) the instance is a closed API: no one can register and no one can log in. The seeded administrator is `admin@hoppscotch.local`; set `HOPPSCOTCH_ADMIN_EMAIL` on the hoppscotch service to use your own address. To rotate the token, change `HOPPSCOTCH_INFRA_TOKEN` and redeploy. Keep `DATA_ENCRYPTION_KEY` stable: changing it makes stored secrets unreadable.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `hoppscotch` service); the API base is `https://RAILWAY_PUBLIC_DOMAIN/backend`
- Private URL: `http://hoppscotch.railway.internal:8080` (the API is under `/backend`); PostgreSQL at `postgres.railway.internal:5432`
- Credentials: the variable `HOPPSCOTCH_INFRA_TOKEN` on the `hoppscotch` service is the infra API token; `DATA_ENCRYPTION_KEY` encrypts stored secrets and is not a login; `DATABASE_URL` points at the `postgres` service
- Auth: send `Authorization: Bearer HOPPSCOTCH_INFRA_TOKEN` on every `/backend/v1/infra/*` call. A write with no token answers 401, a write with a wrong token answers 401, and public sign-in answers 404 because no sign-in provider is enabled.
- Health: `GET /backend/ping` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hoppscotch | `ghcr.io/bon5co/hoppscotch-railway:2026.10.1@sha256:f014cfc08714683c6f42a77401f1e82ee19389da491519cd35ed91a0a73023f4` | Web service |
| postgres | `postgres:17.10-trixie` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `HOPPSCOTCH_INFRA_TOKEN` | hoppscotch | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/backend/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/hoppscotch-or-just-updated-open-source-p)
