# Deploy CertMate | (Just Updated) Self-Hosted SSL Certificate Manager, ACME API With Generated Token on Railway

CertMate self-hosted SSL certificate manager, ACME renewal, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/certmate-or-just-updated-self-hosted-ssl)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: a 64 character API token, the session key and the backup passphrase are generated, CertMate is locked behind the token from the first request, and the REST API takes it as a bearer token. CertMate is a self-hosted SSL/TLS certificate manager: Let's Encrypt and other ACME issuance, automatic renewal, certificate import, per-domain download and a REST API.

This template runs one service, **certmate** (a gunicorn process serving the web app and the REST API, with certbot for issuance), with certificates, settings, backups and logs on one volume mounted at `/data`. There is no separate database service to run.

**Locked from boot.** A stock CertMate started without a valid `API_BEARER_TOKEN` comes up in setup mode and answers anonymous callers as an administrator (settings and the API key list returned 200 with no credential when reproduced on the stock image). It also writes to four separate directories under `/app` that one Railway volume cannot cover, and cannot write a root-owned volume. This template's image refuses to start without a valid token, moves every data directory under `/data`, fixes the volume permissions, drops to an unprivileged user and trusts the proxy headers Railway sends.

**What persists.** Certificates, private keys, settings, users and automatic backups live on the volume at `/data`. Backups are encrypted with `CERTMATE_BACKUP_PASSPHRASE`, a generated variable you should copy somewhere safe: CertMate never stores it, and a backup is only restorable with it.

**Using the web interface.** Open the public URL. The first screen asks for the `API_BEARER_TOKEN` value from the service variables once, to create the administrator account.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `certmate` service)
- Private URL: `http://certmate.railway.internal:8080`
- Credentials: the variable `API_BEARER_TOKEN` on the `certmate` service (64 characters)
- Auth: send the header `Authorization: Bearer API_BEARER_TOKEN_VALUE` (the value of the `API_BEARER_TOKEN` variable) on every `/api` request; without it the API answers `401`
- Health: `GET /health` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| certmate | `ghcr.io/bon5co/certmate-railway:2.55.2@sha256:0b50fc8d30ee9a6eed6d2b70109de3f0e782d033a1390b9a44f5e41c6853d5ff` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET_KEY` | (secret) |
| `API_BEARER_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/certmate-or-just-updated-self-hosted-ssl)
