# Deploy Zitadel | (Just Updated) OIDC and SAML Identity Provider, Admin Login and API Token Ready on Railway

Zitadel identity provider: OIDC, SAML, SSO, generated admin and API token

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zitadel-or-just-updated-oidc-and-saml-id)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: the admin password and the master key are generated at deploy time, an API service account is created on first boot, and its access token is printed to the deploy log. The contract below lists every URL, variable name and the one script that proves it works.

Zitadel is an open-source identity and access management server: OpenID Connect, OAuth 2.0, SAML 2.0 and SCIM sign-in, single sign-on, passkeys, multi-factor authentication, multi-tenant organizations and a complete gRPC and REST API. This template runs Zitadel together with a PostgreSQL database.

This template runs two services. `zitadel` is the official **ZITADEL v4.20.0** binary in a small Alpine wrapper image (pinned by digest, because the upstream image has no shell). The wrapper reads the public domain from Railway, waits for the database, and starts the stock server with the console login (Login V1) enabled, so one service serves the console, the sign-in pages and the API. On first boot it creates the instance, a console admin user from `ZITADEL_ADMIN_PASSWORD`, and an IAM_OWNER service account named `railway-agent` whose personal access token never expires. `postgres` is the official **postgres:17** image (pinned by digest) with a volume at `/var/lib/postgresql`, reachable only on the private network.

All identity data lives in PostgreSQL. The `zitadel` volume at `/zitadel-data` holds only the service account token file. The admin password, master key and token are the same after every redeploy. Allow roughly two minutes for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `zitadel` service, used as `ZITADEL_URL`. It serves the console at `/ui/console`, sign-in at `/ui/login`, OIDC at `/.well-known/openid-configuration` and the REST API under `/management/v1`, `/admin/v1` and `/v2`.
- Private URL: `http://zitadel.railway.internal:8080`
- Credentials: console admin login name `admin@zitadel.example.com` with the password in `ZITADEL_ADMIN_PASSWORD`; API access token in the deploy log of the `zitadel` service as the line `ZITADEL_API_PAT=...` (printed on every boot). `ZITADEL_MASTERKEY` encrypts secrets in the database and must never change.
- Auth: send `Authorization: Bearer ZITADEL_API_PAT` to the API
- Health: `GET /debug/healthz` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| zitadel | `ghcr.io/bon5co/zitadel-railway:4.20.0@sha256:4a91e636ca4df14f71502b18744bb2169acb85a2a46e5a7b7137cd29434d75c5` | Web service |
| postgres | `postgres:17@sha256:31ba9c94a03ada9988f2bb493a22a75eef3a185884533e5cdbcd498ea835b08f` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ZITADEL_ADMIN_PASSWORD` | zitadel | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/debug/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/zitadel-data`
- **Volume:** `/var/lib/postgresql`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/zitadel-or-just-updated-oidc-and-saml-id)
