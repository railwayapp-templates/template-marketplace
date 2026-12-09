# Deploy Kan | (Just Updated) Open Source Trello Alternative, Self-Hosted Kanban Board on Railway

Kan self-hosted kanban board, open source Trello alternative, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kan-or-just-updated-trello-alternative-y)

## About

Kan is an open source Trello alternative and self-hosted kanban board: boards, lists, cards, labels, members, comments, checklists, activity history, public board sharing, Trello import and a REST API with API keys. This template deploys it as two services, the Kan app and a Postgres database, and asks you for nothing: the auth secret is generated, the database is wired, and the deploy form can be submitted empty.

Kan ships upstream as an all-in-one web and REST API image, plus a separate run-once `kan-migrate` container that applies the drizzle schema. Railway starts every service in a project at the same time, so a template that models the migration as its own service starts the app against an empty database and leaves a job container in the project afterwards with nothing to do.

This template runs the migration inside the app container's entrypoint, before the server accepts a request, so the ordering is real rather than a race. The app image is a thin wrapper over the official `ghcr.io/kanbn/kan` image on its 0.8 line (Kan is 0.x, so the minor is its breaking line), rebuilt weekly, so patch releases arrive on a redeploy and 0.9 never arrives unannounced. The database is `postgres:19-alpine` on a volume.

Kan also needs to know its own public origin: unset, Better Auth signs cookies for `localhost`, sign-in bounces and workspace invite links point somewhere that does not exist. Railway only knows the domain at run time, so the entrypoint derives `NEXT_PUBLIC_BASE_URL`, `BETTER_AUTH_URL` and `BETTER_AUTH_TRUSTED_ORIGINS` from `RAILWAY_PUBLIC_DOMAIN` on every boot. A custom domain works the same way: set `NEXT_PUBLIC_BASE_URL` yourself and the entrypoint leaves it alone.

Two failure modes are turned into refusals rather than silent damage. With no `POSTGRES_URL`, Kan falls back to an in-container PGLite file and every board disappears on the next redeploy; with no `BETTER_AUTH_SECRET`, sessions are forgeable. The entrypoint exits with a named error on either. Email and password sign-in is switched on in the image (Kan disables it unless told otherwise), so there is no OAuth application to create before you can log in.

Sign-up is open on purpose: Kan has no admin account, each user gets their own workspaces, and closing sign-up before the first account exists would lock you out. Create your account, then add a `NEXT_PUBLIC_DISABLE_SIGN_UP` variable set to `true` and redeploy to close it (checked: with it set, sign-up answers 400).

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `kan` service)
- Private URL: `http://kan.railway.internal:8080`
- Credentials: none are template variables; an agent registers its own account with `POST /api/auth/sign-up/email` and creates an API key with `POST /api/auth/api-key/create`
- Auth: the REST API at `/api/v1` takes the key in an `x-api-key` header and answers `401` without it
- Health: `GET /api/v1/health` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kan | `ghcr.io/bon5co/kan-railway:0.8` | Web service |
| postgres | `postgres:19-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `BETTER_AUTH_SECRET` | kan | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/kan-or-just-updated-trello-alternative-y)
