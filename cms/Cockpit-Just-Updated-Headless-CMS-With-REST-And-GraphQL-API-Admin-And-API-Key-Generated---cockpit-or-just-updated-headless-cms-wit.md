# Deploy Cockpit | (Just Updated) Headless CMS With REST And GraphQL API, Admin And API Key Generated on Railway

Cockpit headless CMS with REST and GraphQL API, SQLite on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cockpit-or-just-updated-headless-cms-wit)

## About

**Built for an LLM agent to deploy and use.** The deploy form has three generated fields and nothing to fill in: the administrator password, the API key and the signing key are generated, the administrator account and its API key are created at first boot, and content, users and uploads survive redeploys. Cockpit is an open-source, self-hosted headless CMS: you define content models (collections, singletons, trees), edit content in an admin UI, and read and write it through a REST and GraphQL API.

This template runs one service, **cockpit**, on one public domain with a volume at `/var/www/html/storage`. It is the upstream Cockpit 2.14.1 image pinned by digest, with SQLite storage, so the user table, the content models, the content items and the uploaded assets all sit on the volume.

**No install form and no default login.** The stock image opens a `/install` page where the first visitor becomes the administrator, and ships a constant signing key. This wrapper creates the administrator `admin` at boot from the generated `COCKPIT_ADMIN_PASSWORD` (32 characters), stores the generated `COCKPIT_API_KEY` (40 characters) as that account's API key, and takes the signing key from the generated `COCKPIT_SEC_KEY` (48 characters), so no two deploys share a key. The password is set only when the account is created, so one changed in the admin UI survives a redeploy; the API key follows the variable, so rotating it and redeploying changes the key. The healthcheck is `/api/system/healthcheck`, which answers 200 once the server is up.

**What the wrapper fixes for Railway.** Railway mounts a volume owned by root and the image runs unprivileged, so the entrypoint creates the storage folders before the server starts. The upstream web server config already answers 403 for any `.sqlite` file. The entrypoint also points the web server at Railway's injected `PORT`.

**Using it.** Sign in at `https://YOUR_DOMAIN/` as `admin` with `COCKPIT_ADMIN_PASSWORD`, create a model under Content, and add items. The API reads items from `/api/content/items/{model}` and `/api/content/item/{model}`, and GraphQL answers at `/api/gql`. Send the API key in the `api-key` header, prefixed with `USR-`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `cockpit` service)
- Private URL: `http://cockpit.railway.internal:8080`
- Credentials: the variables `COCKPIT_ADMIN_PASSWORD` (the password of the fixed user `admin`, not a template variable) and `COCKPIT_API_KEY` on the `cockpit` service
- Auth: the REST and GraphQL API take the header `api-key` set to `USR-` followed by the value of `COCKPIT_API_KEY`. A request with no key or a wrong key answers `412`, and a bearer token that is not a key answers `401`. The admin UI takes a session cookie from `POST /auth/check` with a CSRF token read from the login page.
- Health: `GET /api/system/healthcheck` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cockpit | `ghcr.io/bon5co/cockpit-railway:2.14.1@sha256:6c2b3ceee997b6e4b8c21087546e572ecf0b17f87fe83c92ca0078d3282f328a` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `COCKPIT_API_KEY` | (secret) |
| `COCKPIT_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/system/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/cockpit-or-just-updated-headless-cms-wit)
