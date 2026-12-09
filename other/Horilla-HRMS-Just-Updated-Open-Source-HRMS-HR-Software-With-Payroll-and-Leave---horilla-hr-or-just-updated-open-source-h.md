# Deploy Horilla HRMS | (Just Updated) Open Source HRMS, HR Software With Payroll and Leave on Railway

Horilla open source HRMS with payroll, attendance and leave. Admin seeded.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/horilla-hr-or-just-updated-open-source-h)

## About

Horilla HRMS is a free, open source HRMS (human resource management system) that you host yourself. It covers recruitment, onboarding, employee records, attendance, leave, payroll, assets, performance and helpdesk. This template deploys the Horilla 2.x line with a PostgreSQL database, a persistent volume for uploaded documents, and an administrator account that is created for you at first boot. The deploy form has no fields to fill.

Horilla is a Django application. It needs a PostgreSQL database, a writable media directory for uploaded files (contracts, avatars, payslips), static files collected at boot, and a WSGI server. This template runs two services: **horilla**, the Horilla HRMS image `ghcr.io/bon5co/horilla-railway:2`, which follows the newest 2.x release and is rebuilt weekly, with a volume at `/app/media`; and **postgres**, `postgres:19-alpine`, with a volume at `/var/lib/postgresql` that holds every employee record. Horilla runs Gunicorn with a single worker, because Horilla schedules background jobs in-process with APScheduler and additional workers would run every job more than once.

Two things matter on a public URL. First, Horilla ships a setup wizard whose account-creation endpoint has no authentication, so on a stock deployment the first stranger who finds the URL can create a superuser and sign in. This template blocks the setup routes entirely and seeds the administrator from a per-deployment generated password instead. Second, `MEDIA_ROOT` must point at the mounted volume, or every uploaded document disappears on the next redeploy. Both are handled here, and the deployment refuses to start if the administrator password is empty or is one of the well-known upstream defaults.

The administrator password is re-applied on every boot, so redeploying the service is a working password reset. Horilla's own recovery path is an emailed link, and a fresh deployment has no SMTP server configured.

**First boot takes about 20 minutes.** Horilla 2.x applies its whole migration history on an empty database (measured 21 minutes on a Railway volume), and the public URL answers 502 until it finishes. Later boots start in seconds.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `horilla` service)
- Private URL: `http://horilla.railway.internal:8080`
- Credentials: the variables `HORILLA_ADMIN_PASSWORD` and `HORILLA_ADMIN_EMAIL` on the `horilla` service (the administrator user name is `admin`)
- Auth: `POST /api/v1/auth/login/` with a JSON body of `username` and `password` returns an `access` token; send it as `Authorization: Bearer $TOKEN` on every `/api/v1/` call. The web interface signs in at `/login/`
- Health: `GET /health/` returns 200 without credentials once the first-boot migrations have finished
- Refusals: a write with no credential is refused, `write without key: 401`, and the unauthenticated setup route that would create a superuser is closed, `public signup: 404`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:19-alpine` | Database |
| horilla | `ghcr.io/bon5co/horilla-railway:2` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `SECRET_KEY` | horilla | (secret) |
| `DB_INIT_PASSWORD` | horilla | (secret) |
| `HORILLA_ADMIN_PASSWORD` | horilla | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/media`

**Category:** Other

[View on Railway →](https://railway.com/deploy/horilla-hr-or-just-updated-open-source-h)
