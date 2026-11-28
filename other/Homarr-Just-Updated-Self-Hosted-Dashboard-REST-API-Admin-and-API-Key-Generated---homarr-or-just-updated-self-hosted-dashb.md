# Deploy Homarr | (Just Updated) Self-Hosted Dashboard, REST API, Admin and API Key Generated on Railway

Homarr dashboard with REST API, admin and API key preset, data kept

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/homarr-or-just-updated-self-hosted-dashb)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the encryption key, the administrator's credential and a REST API key are generated, the onboarding wizard is completed at first boot, public sign-up is closed, and the database sits on a volume. Homarr is the open-source, self-hosted dashboard for a homelab or team: boards of apps, widgets and integrations, with a REST API.

This template runs one service, **homarr**: the upstream Homarr 2.13.1 image (pinned by digest) through a thin wrapper, with a volume at `/appdata` holding the SQLite database, the internal Redis dump and trusted certificates. The volume survives redeploys, so boards, apps, users and integrations persist. nginx in the image listens on Railway's injected `PORT`, and the healthcheck is `GET /api/health/live`.

**What the wrapper fixes.** A fresh upstream Homarr serves an onboarding wizard to the first visitor, who becomes the administrator, and it creates no API key, so a public deploy is either claimable by a stranger or waits for a person. The wrapper keeps the public port closed while it completes the wizard on loopback, creates the administrator `admin` from the generated credential, seeds the API key `agent` from the generated token, and only then opens the port. If that bootstrap fails, the port stays closed and the deploy is reported failed instead of serving an unclaimed wizard. It also stops Next.js from binding Railway's port directly, which would bypass nginx.

**Using it.** Sign in at the public URL as `admin` with the value of `HOMARR_ADMIN_PASSWORD`, or call the API with the header `ApiKey: agent.TOKEN` (TOKEN is the value of `HOMARR_API_TOKEN`). Further users are created by invitation from the administrator's side. Integrations that need secrets use `SECRET_ENCRYPTION_KEY`; keep that value, because secrets already stored cannot be read with a different one. To rename the administrator, add a `HOMARR_ADMIN_USERNAME` variable before the first deploy.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `homarr` service)
- Private URL: `http://homarr.railway.internal:8080`
- Credentials: the variable `HOMARR_API_TOKEN` on the `homarr` service is the REST API token (key id `agent`); `HOMARR_ADMIN_PASSWORD` is the password of the user `admin` for the web interface; `SECRET_ENCRYPTION_KEY` encrypts stored integration secrets and is not a login
- Auth: send `ApiKey: agent.TOKEN` (the key id, a dot, then the value of `HOMARR_API_TOKEN`) on every API call. A request with no key or a wrong key answers 401. Public sign-up is closed: registration needs an invitation.
- Health: `GET /api/health/live` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homarr | `ghcr.io/bon5co/homarr-railway:2.13.1@sha256:b63df22c0aa8db1a5aa958b9520a2597a0e5050e37c5d180599ba21344a67711` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `HOMARR_API_TOKEN` | (secret) |
| `HOMARR_ADMIN_PASSWORD` | (secret) |
| `SECRET_ENCRYPTION_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/api/health/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/appdata`

**Category:** Other

[View on Railway →](https://railway.com/deploy/homarr-or-just-updated-self-hosted-dashb)
