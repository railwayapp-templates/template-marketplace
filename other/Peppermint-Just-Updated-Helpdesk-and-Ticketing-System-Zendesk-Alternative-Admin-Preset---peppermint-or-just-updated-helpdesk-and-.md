# Deploy Peppermint | (Just Updated) Helpdesk and Ticketing System, Zendesk Alternative, Admin Preset on Railway

Peppermint helpdesk and ticketing system on PostgreSQL, admin preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/peppermint-or-just-updated-helpdesk-and-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login, the session signing key and the database password are generated at deploy time, PostgreSQL stores the tickets on a volume, and upstream's default `admin@admin.com` / `1234` login does not exist on this deploy. Peppermint is an open-source, self-hosted helpdesk and ticket management system, a Zendesk alternative: collect support requests, assign engineers, track status and keep a client list.

This template runs two services: **peppermint** (the web app and its API on one public domain, with a volume at `/apps/api/uploads` for ticket attachments) and **postgres** (PostgreSQL 17 with a volume mounted at `/var/lib/postgresql`). Tickets, users, clients and settings live in PostgreSQL, so they survive redeploys of either service.

**Ready from boot.** Upstream seeds an administrator with the email `admin@admin.com` and the password `1234`, so a stock public deploy is an open admin console. This template runs the migrations and the seed before the app listens and then renames that account to the generated `ADMIN_EMAIL` with the generated `ADMIN_PASSWORD`, so the default login is never reachable. `SECRET` signs every session token and is generated per deploy instead of upstream's example value. The telemetry call to PostHog is removed.

**Using it.** Sign in at `/api/v1/auth/login` for a token, send it as a Bearer header, and create tickets with `POST /api/v1/ticket/create`. Staff sign in to the web interface at the public URL with the same email and password. The public submit form posts to `/api/v1/ticket/public/create`, which accepts tickets with no credential by design, so anyone with the URL can file a ticket. Email notifications and inbound mail need an SMTP or IMAP server, configured in the admin settings after deploy. The upstream repository is archived and read-only; this template pins its last published image.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `peppermint` service)
- Private URL: `http://peppermint.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `peppermint` service
- Auth: `POST /api/v1/auth/login` with a JSON body `{"email","password"}` returns `{"token"}`; send it as `Authorization: Bearer $TOKEN`. A write without a token or with a wrong token answers `401`. `POST /api/v1/ticket/public/create` is the public submit form and takes no credential.
- Health: `GET /` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17.10-alpine` | Database |
| peppermint | `ghcr.io/bon5co/peppermint-railway:0.5.5@sha256:bc650c52650aa66f21355c6e075421cefaef7408fe69fcebcae2c3c3efff753d` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `SECRET` | peppermint | (secret) |
| `DB_PASSWORD` | peppermint | (secret) |
| `ADMIN_PASSWORD` | peppermint | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/apps/api/uploads`

**Category:** Other

[View on Railway →](https://railway.com/deploy/peppermint-or-just-updated-helpdesk-and-)
