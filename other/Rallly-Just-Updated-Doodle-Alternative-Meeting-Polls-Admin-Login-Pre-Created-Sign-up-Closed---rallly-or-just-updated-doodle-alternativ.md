# Deploy Rallly | (Just Updated) Doodle Alternative, Meeting Polls, Admin Login Pre-Created, Sign-up Closed on Railway

Rallly meeting poll scheduler, Doodle alternative, share dates, get votes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rallly-or-just-updated-doodle-alternativ)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login and the database credentials are generated, the administrator is created at boot with a password you can sign in with (the stock image only offers an emailed one-time code, which needs SMTP), and public registration is closed, so a stranger who finds the domain cannot create an account. Rallly is an open-source meeting scheduling tool: propose dates, share one link, collect votes and find the time that works for everyone, an alternative to Doodle.

This template runs two services: **rallly**, the official `lukevella/rallly` image (4.17.1) pinned by digest through a thin wrapper, and **database**, a PostgreSQL 17 instance with a volume at `/var/lib/postgresql` that holds every poll, vote and user. One public domain serves the web app and its API. The healthcheck is `GET /api/status`. The app keeps nothing on disk, so it has no volume of its own.

**What the wrapper fixes.** The stock image expects a ready-made `DATABASE_URL`, needs its migrations run before the server starts, signs people in only with an emailed one-time code or a social provider, and allows open registration. The wrapper builds the connection string and the public URL from plain Railway variables, binds the server to Railway's injected `PORT`, runs the migrations, creates one verified administrator from `RALLLY_ADMIN_EMAIL` and `RALLLY_ADMIN_PASSWORD`, and sets `REGISTRATION_ENABLED=false`. The administrator is created only when no user with that address exists and the password is stored in the database, so a redeploy never overwrites a password you changed.

**Using it.** Open the domain, sign in with `RALLLY_ADMIN_EMAIL` and `RALLLY_ADMIN_PASSWORD`, and finish the one-time space setup page that Rallly shows after the first login. Polls can be created and shared by link. Email and file storage are optional: without SMTP no notification mail is sent, and without S3 avatars and attachments are off; add the upstream `SMTP_*` or `S3_*` variables to the `rallly` service to turn them on. The REST API of Rallly needs a paid plan upstream, so an agent drives the same session API the web app uses.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `rallly` service)
- Private URL: `http://rallly.railway.internal:8080`
- Credentials: the variables `RALLLY_ADMIN_EMAIL` and `RALLLY_ADMIN_PASSWORD` on the `rallly` service (plain text)
- Auth: `POST /api/better-auth/sign-in/email` with JSON `{"email","password"}` and an `origin` header equal to the public URL sets a session cookie; send the cookie jar on every later call to `/api/better-auth/*`
- Health: `GET /api/status` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `postgres:17@sha256:b60e90042aa6b8dbecd58e224b3e36114dbf8ad754465264c2476ad58a86e45c` | Database |
| rallly | `ghcr.io/bon5co/rallly-railway:4.17.1@sha256:a3002466002b0ae484282ed8e31dcfe6c9770e24b212b64c917133f2612ae9a3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `DB_USER` | rallly | (secret) |
| `SECRET_PASSWORD` | rallly | (secret) |
| `RALLLY_ADMIN_PASSWORD` | rallly | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/rallly-or-just-updated-doodle-alternativ)
