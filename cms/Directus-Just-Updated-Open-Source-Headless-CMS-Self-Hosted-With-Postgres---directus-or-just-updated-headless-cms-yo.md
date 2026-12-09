# Deploy Directus | (Just Updated) Open Source Headless CMS, Self-Hosted With Postgres on Railway

Directus self-hosted headless CMS: REST and GraphQL API, admin seeded

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/directus-or-just-updated-headless-cms-yo)

## About

Directus is an open-source headless CMS and data platform: point it at a SQL database and it gives you an admin app, a REST and GraphQL API, roles and permissions, file storage, flows and webhooks over your own schema. This template deploys self-hosted Directus with the administrator account already created, because a stock Directus deploy creates no user at all and offers no way to make one. The deploy form has no fields to fill.

This template runs Directus on the 12 line as two services: the app itself with its file library on a persistent volume, and PostgreSQL 19 (the `postgres:19-alpine` image) for the schema, content, users and permissions. The Directus image is rebuilt weekly from upstream's rolling `directus/directus:12` tag, so a redeploy picks up patch releases without any change to the template. The administrator is seeded during the boot sequence, before the public port is ever opened, and the password is re-applied on every boot, so a redeploy doubles as a working password reset. The volume is ownership-repaired before Directus starts, because Railway mounts volumes as root while the Directus image runs as an unprivileged user. `SECRET` is generated once per deployment and published as a template variable, so sessions and tokens survive a restart. The app honours Railway's injected port and is healthchecked on `/server/ping`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `directus` service)
- Private URL: `http://directus.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD`, set on the `directus` service
- Auth: `POST /auth/login` with JSON `{"email","password"}` returns `data.access_token`; send it as `Authorization: Bearer TOKEN`. Without a token a read of private data answers `401` and a write answers `403`; a wrong token answers `401`
- Health: `GET /server/ping` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| directus | `ghcr.io/bon5co/directus-railway:12` | Web service |
| postgres | `postgres:19-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET` | directus | (secret) |
| `ADMIN_PASSWORD` | directus | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/server/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/directus/uploads`
- **Volume:** `/var/lib/postgresql`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/directus-or-just-updated-headless-cms-yo)
