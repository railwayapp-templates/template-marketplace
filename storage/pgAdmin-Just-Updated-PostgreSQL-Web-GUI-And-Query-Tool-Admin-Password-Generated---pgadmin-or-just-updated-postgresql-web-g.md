# Deploy pgAdmin | (Just Updated) PostgreSQL Web GUI And Query Tool, Admin Password Generated on Railway

pgAdmin 4 PostgreSQL web GUI and query tool, settings kept on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgadmin-or-just-updated-postgresql-web-g)

## About

**Built for an LLM agent to deploy and use.** The deploy form has one generated field and nothing to fill in: the administrator password is generated, the administrator account is created at first boot, and saved servers, users and settings survive redeploys. pgAdmin 4 is the open-source web GUI and query tool for PostgreSQL: you register a database server once, then browse schemas, edit data, run SQL and manage roles from the browser.

This template runs one service, **pgadmin**, on one public domain with a volume at `/var/lib/pgadmin`. It is the upstream pgAdmin 4 9.19.0 image pinned by digest, in server mode, with the configuration database (users, saved server connections, settings, sessions) in SQLite on the volume.

**No default login.** The administrator is `admin@pgadmin.dev`, created by the upstream entrypoint on first boot from the generated `PGADMIN_DEFAULT_PASSWORD` (32 characters). The wrapper refuses to start if that variable is empty. The password is applied only when the account is created, so one changed in the pgAdmin UI survives a redeploy.

**What the wrapper fixes for Railway.** Railway mounts a volume owned by root and the stock image runs as an unprivileged user, so the wrapper starts as root and lets the upstream entrypoint chown `/var/lib/pgadmin` before it drops privileges. It points the server at Railway's injected `PORT`. It turns off the session pinning to client IP and user agent, because the Railway edge address changes between requests and would sign you out at random. It disables the mail relay, the master-password prompt and the update check, none of which work in a container.

**Using it.** Sign in at `https://YOUR_DOMAIN/` with `admin@pgadmin.dev` and `PGADMIN_DEFAULT_PASSWORD`, choose Add New Server, and enter the host, port, user and password of your PostgreSQL service. On Railway use the private host `POSTGRES_SERVICE_NAME.railway.internal` and port `5432` from the same project, or the TCP proxy host for a database elsewhere.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `pgadmin` service)
- Private URL: `http://pgadmin.railway.internal:8080`
- Credentials: the variable `PGADMIN_DEFAULT_PASSWORD` on the `pgadmin` service (the password of the fixed user `admin@pgadmin.dev`, which is not a template variable)
- Auth: sign in with `POST /authenticate/login` (form fields `email`, `password`, `csrf_token` read from the `/login` page) to get a session cookie; API calls then send that cookie, the header `X-pgA-CSRFToken` set to the `csrf_token` value published in `/browser/js/utils.js`, and a `Referer` header. A request with no session answers `401`.
- Health: `GET /misc/ping` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgadmin | `ghcr.io/bon5co/pgadmin-railway:9.19.0@sha256:641b229decc0c466736facdc35473f49e174ee1e76d5b68e376f627ad2838b71` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PGADMIN_DEFAULT_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/misc/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/pgadmin`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pgadmin-or-just-updated-postgresql-web-g)
