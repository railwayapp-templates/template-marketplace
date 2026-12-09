# Deploy Mathesar | (Just Updated) Postgres Web GUI, Open Source Airtable Alternative on Railway

Mathesar Postgres web GUI: spreadsheet view of your tables, admin seeded.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mathesar-or-just-updated-postgres-spread)

## About

Mathesar is an open source web GUI for your own PostgreSQL database, a self hosted alternative to Airtable that keeps everything in plain Postgres. It presents your real tables as spreadsheets: edit cells, add columns, follow foreign keys, filter and sort, and share saved explorations, while your other applications keep reading and writing the same tables normally. This template deploys Mathesar on the 0.12 line with a PostgreSQL database, and the instance is claimed before it is ever reachable. The deploy form has no fields to fill.

Mathesar is a Django application served by Gunicorn, with its own internal Postgres database for users, permissions and saved explorations. This template runs two services: **mathesar**, the wrapper image `ghcr.io/bon5co/mathesar-railway:0.12`, which follows the newest 0.12 release and is rebuilt weekly, with a volume at `/data`; and **postgres**, `postgres:19-alpine`, with a volume at `/var/lib/postgresql`. Two things decide whether a hosted deploy behaves.

**The installation wizard authenticates nobody.** Stock Mathesar serves `/complete_installation/` to any visitor until a superuser exists, and the account that form creates is a superuser that is logged straight in. Upstream's boot sequence creates no user and offers no variable that seeds one, so on a public URL the first stranger to load the page owns the deployment, and the loss is permanent because password recovery is an emailed link and a fresh deploy has no mail server. This template seeds the administrator **before the web server binds its port**, refuses to start at all without a password, and re-applies that password on every boot, so a redeploy is a working password reset.

**Uploaded files need a disk.** Mathesar stages imported CSV and TSV data on the filesystem under `MEDIA_ROOT`, which defaults to a path inside the container. Without a volume those in-progress imports disappear on every redeploy. This template mounts a volume and points `MEDIA_ROOT` at it.

Beyond that: the image follows one release line on an application that runs database migrations forward on boot, Gunicorn's worker count is read from the container's own CPU and memory limits instead of a fixed number, and the fallback that silently starts a throwaway Postgres inside the app container is deliberately not enabled, so a misconfigured database fails loudly instead of quietly storing your data somewhere that does not survive a restart.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `mathesar` service)
- Private URL: `http://mathesar.railway.internal:8080`
- Credentials: the variable `MATHESAR_ADMIN_PASSWORD` on the `mathesar` service (the administrator user name is `admin`)
- Auth: a Django session. `GET /auth/login/` sets the `csrftoken` cookie, then `POST /auth/login/` with `username`, `password` and `csrfmiddlewaretoken` sets `sessionid`. Send the cookies plus `X-CSRFToken` and a `Referer` header on every write. The JSON-RPC API is `POST /api/rpc/v0/`
- Health: `GET /auth/login/` returns 200 without credentials
- Refusals: a write with no session is refused, `write without key: 401`, and a stranger's POST to the installation form is refused, `public signup: 403`; with a valid CSRF token the installation form redirects and creates nothing, so the user list still holds one user

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mathesar | `ghcr.io/bon5co/mathesar-railway:0.12` | Web service |
| postgres | `postgres:19-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_KEY` | mathesar | (secret) |
| `POSTGRES_PASSWORD` | mathesar | (secret) |
| `MATHESAR_ADMIN_PASSWORD` | mathesar | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/mathesar-or-just-updated-postgres-spread)
