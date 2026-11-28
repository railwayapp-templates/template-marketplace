# Deploy LibreDB Studio | (Just Updated) Web SQL Editor For PostgreSQL, MySQL And MongoDB, Admin Password Generated on Railway

LibreDB Studio web SQL editor for PostgreSQL, MySQL, SQLite, MongoDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/libredb-studio-or-just-updated-web-sql-e)

## About

**Built for an LLM agent to deploy and use.** The deploy form has two generated fields and nothing to fill in: the administrator password and the session secret are generated, the administrator account is created at first boot, and saved connections, queries, history and accounts survive redeploys. LibreDB Studio is an open-source, self-hosted web SQL editor and database console: it connects to PostgreSQL, MySQL, SQLite, MongoDB, Redis, DuckDB and more, runs queries, browses schemas and keeps saved queries and history.

This template runs one service, **libredb-studio**, on one public domain with a volume at `/app/data`. It is the upstream LibreDB Studio 1.3.0 image pinned by digest, started with server-side SQLite storage, so the account table, saved connections, saved queries, history and the built-in sample database all sit on the volume instead of in one browser's local storage.

**No default login and no sign-up race.** The administrator `admin@example.com` is created at boot from the generated `ADMIN_PASSWORD` (32 characters), and `JWT_SECRET` (48 characters) signs the sessions, so a redeploy does not sign everyone out. The healthcheck is `/api/health`, which answers 200 once the server is up.

**What the wrapper fixes for Railway.** Upstream's default storage mode keeps everything in the browser, so a fresh deploy looks empty on every device and an agent has nowhere durable to save a connection. The wrapper switches it to SQLite on the volume. Upstream already honours Railway's injected `PORT` and fixes the ownership of a root-owned volume at start.

**Using it.** Sign in at `https://YOUR_DOMAIN/` as `admin@example.com` with `ADMIN_PASSWORD`. A connection to the built-in "Sample (Employees)" SQLite database is already there to try queries on. Add your own PostgreSQL, MySQL, MongoDB or Redis connection from the connection screen; the service must be able to reach it, for example over Railway's private network with `postgres.railway.internal`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `libredb-studio` service)
- Private URL: `http://libredb-studio.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `libredb-studio` service, for the fixed email `admin@example.com` (the email is not a template variable)
- Auth: `POST /api/auth/login` with JSON `email` and `password` returns a session cookie, which the other routes take. A write with no session answers `401` and a login with the wrong password answers `401`.
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| libredb-studio | `ghcr.io/bon5co/libredb-studio-railway:1.3.0@sha256:8132b5bb5e143fbedaa4c80dad6a9802412f90f233f7958c4d8d6f5215386ca0` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/libredb-studio-or-just-updated-web-sql-e)
