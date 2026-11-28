# Deploy Forgejo | (Just Updated) Self-Hosted Git Server & GitHub Alternative, Admin Created at Boot on Railway

Forgejo self-hosted Git server with REST API and admin account set at boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/forgejo-or-just-updated-self-hosted-git-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator password and the secret key are generated at deploy time, the administrator account `forgejo-admin` is created at first boot, and every write answers `401` until that password is sent. Forgejo is an open-source self-hosted Git server, a GitHub alternative: repositories over HTTPS, issues, pull requests, packages and a REST API.

This template runs one service, **forgejo** (the web UI, the REST API and git over HTTPS behind one public domain), with a volume mounted at `/data` holding the SQLite database, repositories and attachments. They survive redeploys.

**Locked from boot.** A stock Forgejo container opens the install wizard, which any visitor can complete, and leaves registration open. This template's image ships with the install locked, registration closed and new repositories private. At every boot, once the server answers, it creates the administrator `forgejo-admin` from `FORGEJO_ADMIN_PASSWORD` (32 generated alphanumerics) or resets that account's password to the variable's value. The official Forgejo 17.0.1 image is pinned by digest. SSH is off because Railway cannot give one service both an HTTP healthcheck and a TCP proxy, so clone, push and pull use HTTPS.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `forgejo` service)
- Private URL: `http://forgejo.railway.internal:8080`
- Credentials: the variable `FORGEJO_ADMIN_PASSWORD` on the `forgejo` service; the username is the fixed value `forgejo-admin`
- Auth: HTTP basic (`forgejo-admin:$FORGEJO_ADMIN_PASSWORD`) on every write and every private read; a write without it or with a wrong password answers `401`. Git over HTTPS uses the same pair
- Health: `GET /api/healthz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| forgejo | `ghcr.io/bon5co/forgejo-railway:17.0.1@sha256:10f7de6d2f069cf568c9a6448d05732777e46b54a1d982be8d1c06f095a66c0c` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET_KEY` | (secret) |
| `FORGEJO_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/forgejo-or-just-updated-self-hosted-git-)
