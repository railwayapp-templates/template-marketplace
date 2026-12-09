# Deploy Listmonk | (Just Updated) Self-Hosted Newsletter Manager, Open Source Mailchimp Alternative on Railway

Self-hosted Listmonk newsletter and mailing list manager on Postgres 19

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/listmonk-or-just-updated-mailchimp-alter)

## About

**Built for an LLM agent to deploy and use.** Listmonk is a self-hosted newsletter and mailing list manager: subscriber lists, segmentation with SQL queries, campaign templates, transactional mail, bounce processing, analytics and a full REST API, in a single Go binary backed by PostgreSQL. It is the open source alternative to Mailchimp, Sendinblue and Campaign Monitor. This template deploys Listmonk 6 with PostgreSQL 19. The deploy form has no fields to fill: the admin password and the database password are generated, the super admin account exists before the service is reachable, its public URL is already configured, and a login rate limit sits in front of it.

The template runs two services: **listmonk**, a thin wrapper around the official `listmonk/listmonk` image on its major line (`ghcr.io/bon5co/listmonk-railway:6`, rebuilt weekly from the newest stable 6.x release) with a volume at `/listmonk/uploads` for media uploaded through the campaign editor; and **postgres**, the official `postgres` image on major line 19 (alpine) with a volume at `/var/lib/postgresql` that holds every list, subscriber and campaign. One public domain serves the admin dashboard, the REST API and the public subscription pages.

**What the wrapper fixes.** Nobody is logged in until somebody claims a stock instance: `listmonk --install` creates an administrator only when `LISTMONK_ADMIN_USER` and `LISTMONK_ADMIN_PASSWORD` are set, and without them the login page turns into a first-time-setup form that any visitor can submit to become Super Admin. The wrapper seeds a real dashboard account from a generated password before the service is reachable, refuses to boot on an empty password, and re-applies the password on every boot, so a redeploy is a working password reset. It also writes the deployment's own domain into `app.root_url` (a database setting that defaults to `http://localhost:9000` and is the base of every unsubscribe link, tracking pixel and archive link), disables the stock `smtp.yoursite.com` placeholder, and runs nginx in front with a login rate limit keyed on the first address of `X-Forwarded-For`, because Listmonk has no login throttle.

**Using it.** Open the public URL at `/admin`, sign in as `admin` with the value of `LISTMONK_ADMIN_PASSWORD` from the listmonk service variables, and configure your SMTP provider under Settings, SMTP, or set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` and `SMTP_FROM_EMAIL` as variables on the listmonk service and redeploy to have them written in. Optional: `SMTP_AUTH_PROTOCOL` (login, plain, cram, none) and `SMTP_TLS_TYPE` (STARTTLS, TLS, none).

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `listmonk` service)
- Private URL: `http://listmonk.railway.internal:8080`
- Credentials: the variables `LISTMONK_ADMIN_PASSWORD` and `LISTMONK_ADMIN_EMAIL` on the `listmonk` service; add a `LISTMONK_ADMIN_USER` variable to change the user name (default `admin`, not a template variable)
- Auth: `POST /admin/login` with the form fields `username` and `password` answers 302 and sets a `session` cookie; send that cookie on every call under `/api/`
- Health: `GET /health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:19-alpine` | Database |
| listmonk | `ghcr.io/bon5co/listmonk-railway:6` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `LISTMONK_db__password` | listmonk | (secret) |
| `LISTMONK_ADMIN_PASSWORD` | listmonk | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/listmonk/uploads`

**Category:** Other

[View on Railway →](https://railway.com/deploy/listmonk-or-just-updated-mailchimp-alter)
