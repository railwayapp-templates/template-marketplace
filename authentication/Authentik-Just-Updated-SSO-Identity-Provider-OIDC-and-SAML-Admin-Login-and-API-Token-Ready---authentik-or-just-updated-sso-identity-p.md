# Deploy Authentik | (Just Updated) SSO Identity Provider, OIDC and SAML, Admin Login and API Token Ready on Railway

Authentik SSO identity provider: OIDC, SAML, LDAP, generated admin login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/authentik-or-just-updated-sso-identity-p)

## About

**Built for an LLM agent to deploy and use.** There is no setup wizard and nothing to fill in: the admin password and an API token are generated at deploy time, the contract below lists every URL and variable name, and one working script authenticates against the REST API and creates a group.

Authentik is an open-source identity provider and SSO platform: OpenID Connect, OAuth2, SAML, LDAP and proxy providers, flexible login flows, MFA, and user and group management. This template runs the official Authentik server image together with a PostgreSQL database, and keeps both on Railway volumes so users, applications and flows survive redeploys.

This template runs two services. `authentik` is the official **ghcr.io/goauthentik/server** image (pinned by digest) started as `ak allinone`, which runs the web server and the background worker in one container, with a volume at `/data`. `postgres` is the official **postgres:17** image (pinned by digest) with a volume at `/var/lib/postgresql`, reachable only on the private network. On first boot Authentik runs its database migrations, which take a few minutes, then creates the `akadmin` user from `AUTHENTIK_BOOTSTRAP_PASSWORD` and `AUTHENTIK_BOOTSTRAP_EMAIL` and registers `AUTHENTIK_BOOTSTRAP_TOKEN` as an API token for it. Update checks and startup analytics are disabled.

The server listens on `[::]:$PORT`, so Railway's healthcheck and the private network (IPv6) both reach it. The container runs as root only so it can fix ownership of the root-owned Railway volume; Authentik then drops privileges itself. Allow roughly 150 seconds for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://`, on the `authentik` service (set `AUTHENTIK_URL` to it, no trailing slash)
- Private URL: `http://authentik.railway.internal:8080`
- Credentials: user `akadmin`, password in `AUTHENTIK_BOOTSTRAP_PASSWORD`, API token in `AUTHENTIK_BOOTSTRAP_TOKEN` (both on the `authentik` service)
- Auth: `Authorization: Bearer $AUTHENTIK_BOOTSTRAP_TOKEN` on every `/api/v3/` call; anonymous requests get 403; the web interface is at `/if/admin/` and takes the `akadmin` password
- Health: `GET /api/v3/` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17@sha256:31ba9c94a03ada9988f2bb493a22a75eef3a185884533e5cdbcd498ea835b08f` | Database |
| authentik | `ghcr.io/goauthentik/server:2026.8.5@sha256:602227a86455d6772e3d16b7d852713c4f864f40df5df894abd1285bb53979a5` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `AUTHENTIK_SECRET_KEY` | authentik | (secret) |
| `AUTHENTIK_BOOTSTRAP_TOKEN` | authentik | (secret) |
| `AUTHENTIK_BOOTSTRAP_PASSWORD` | authentik | (secret) |
| `AUTHENTIK_POSTGRESQL__PASSWORD` | authentik | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'export AUTHENTIK_LISTEN__HTTP="[::]:${PORT:-9000}" AUTHENTIK_POSTGRESQL__USER=postgres AUTHENTIK_POSTGRESQL__NAME=postgres AUTHENTIK_DISABLE_UPDATE_CHECK=true AUTHENTIK_DISABLE_STARTUP_ANALYTICS=true; echo "authentik boot uid=$(id -u) listen=$AUTHENTIK_LISTEN__HTTP data_owner=$(stat -c %u:%g /data)"; exec dumb-init -- ak allinone'`
- **Healthcheck:** `/api/v3/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/authentik-or-just-updated-sso-identity-p)
