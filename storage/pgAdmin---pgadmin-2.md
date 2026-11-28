# Deploy pgAdmin on Railway

pgAdmin web UI for PostgreSQL: deploy, log in, register any database

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgadmin-2)

## About

Deploying this template provisions one service in your Railway project:

| Component | Type | Source / Image | Persistent Volume | Public URL | Description |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`pgadmin`** | Service | `wotonews/pgadmin-ha:v9.18-2` | Yes (`/var/lib/pgadmin`) | Generate one | pgAdmin web UI — login and register your databases. |

Railway gives this service exactly what pgAdmin needs in production: a
persistent volume for session state and the SQLite registry, TLS at the edge
(proxy headers pre-wired), and an injected listen port. The image runs as
root only for the boot chown of the mounted volume, then drops to the pgAdmin
user — the official container pattern — so sessions survive restarts on
Railway's volume semantics.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgadmin | `wotonews/pgadmin-ha:v9.18-2` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PGADMIN_DEFAULT_EMAIL` | admin@template.local | Login email for the pgAdmin web UI. Placeholder default — pgAdmin never sends mail; change it or keep it. |
| `PGADMIN_DEFAULT_PASSWORD` | (secret) | Login password for the pgAdmin web UI. Auto-generated; rotate any time inside pgAdmin. |

## Configuration

- **Volume:** `/var/lib/pgadmin`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pgadmin-2)
