# Deploy Gitea Mirror | (Just Updated) GitHub to Gitea and Forgejo Backup, Admin Preset, Data Survives Redeploys on Railway

Gitea Mirror: back up GitHub repos to Gitea or Forgejo, admin preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gitea-mirror-or-just-updated-github-to-g)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill, and the admin account is created for you at first boot, so nobody can claim the instance by opening the page first. Gitea Mirror is an open-source, self-hosted service that backs up GitHub repositories, organisations and starred repositories into your own Gitea or Forgejo server and keeps them in sync on a schedule.

This template runs one service, **gitea-mirror**: a Bun and Astro web app with its SQLite database and generated secrets on a volume mounted at `/app/data`. You connect a GitHub token and a Gitea or Forgejo token on its Configuration page (or through the API), pick what to mirror, and it keeps the copies current.

**Admin preset.** Upstream lets the first visitor register and become the only admin, so a fresh public deploy belongs to whoever finds the URL first, and an agent has no login to use. This template generates `ADMIN_EMAIL` and `ADMIN_PASSWORD` per deploy and creates that account at first boot; upstream then refuses every further sign-up. Redeploys keep the account, the database and the secrets because they live on the volume.

**Using it.** Sign in at your domain with the two variables, or use the API: sign in once, create an API key (`gm_` prefix), and send it in the `x-api-key` header on every call. Keys can be read only or full access, and a key cannot mint more keys.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `gitea-mirror` service; also in the variable `BETTER_AUTH_URL`)
- Private URL: `http://gitea-mirror.railway.internal:8080`
- Credentials: `ADMIN_EMAIL` and `ADMIN_PASSWORD` (generated; the API key is created from them)
- Auth: sign in with `POST /api/auth/sign-in/email` (JSON body, an `Origin` header equal to `BETTER_AUTH_URL`), create a key with `POST /api/auth/api-key/create` using that session cookie, then send the key as the `x-api-key` header; a call without a key or with a wrong key answers `401`
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gitea-mirror | `ghcr.io/bon5co/gitea-mirror-railway:3.51.7@sha256:85478a63ad492af3d883fad4a6750da422f180c72729e22bf7afbfd1c8e604ed` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/gitea-mirror-or-just-updated-github-to-g)
