# Deploy Casdoor | (Just Updated) SSO and OIDC Identity Provider, Postgres, Admin Password Generated on Deploy on Railway

Casdoor SSO and OIDC identity server, Postgres, generated admin password

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/casdoor-or-just-updated-sso-and-oidc-ide)

## About

**Built for an LLM agent to deploy and use.** There is no welcome-page password step and nothing to fill in: the `admin` password is generated at deploy time and valid from the first boot. The contract below lists every URL, variable name and the one script that proves it works.

Casdoor is an open-source identity and access management (IAM) platform: single sign-on (SSO), OAuth 2.0 and OpenID Connect (OIDC) provider, SAML, LDAP, social login, multi-factor authentication and an admin UI, with SDKs for most languages. This template runs Casdoor together with a PostgreSQL database.

This template runs two services. `casdoor` is the official **Casdoor 4.25.0** image (`casbin/casdoor`, pinned by digest). It is stateless: organizations, applications, users and signing certificates all live in PostgreSQL. `postgres` is the official **postgres:17** image (pinned by digest) with a volume at `/var/lib/postgresql`, reachable only on the private network. The `casdoor` start command waits for the database, points Casdoor at it, sets the public origin from the Railway domain (so the OIDC issuer URL is right) and hands the generated admin password to the stock server, so the same values apply after every redeploy. Allow about a minute for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `casdoor` service, used below as `CASDOOR_URL`. It serves the admin UI at `/`, the REST API under `/api`, OIDC discovery at `/.well-known/openid-configuration` and the OAuth endpoints under `/login/oauth`.
- Private URL: `http://casdoor.railway.internal:8080`
- Credentials: the built-in administrator `admin` (organization `built-in`) with the password in `CASDOOR_ADMIN_PASSWORD`. The database password is `DB_PASSWORD`, shared with the `postgres` service as `POSTGRES_PASSWORD`.
- Auth: POST the login to `/api/login` (body below) and keep the session cookie, or read `clientId` and `clientSecret` of the `app-built-in` application after login and send them as HTTP basic auth. There is no default `123` password.
- Health: `GET /api/health` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| casdoor | `casbin/casdoor:v4.25.0@sha256:a63e7a78257c43c90b22a49bf93becca7007dc47b4f97bec763aa50bcc9c9ee9` | Web service |
| postgres | `postgres:17@sha256:31ba9c94a03ada9988f2bb493a22a75eef3a185884533e5cdbcd498ea835b08f` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_PASSWORD` | casdoor | (secret) |
| `CASDOOR_ADMIN_PASSWORD` | casdoor | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export runmode=prod driverName=postgres dbName=postgres origin="https://$RAILWAY_PUBLIC_DOMAIN" initAdminPassword="$CASDOOR_ADMIN_PASSWORD" dataSourceName="user=postgres password=$DB_PASSWORD host=$DB_HOST port=5432 sslmode=disable dbname=postgres"; sed -i "s/^httpport = .*/httpport = $PORT/" /conf/app.conf; until nc -z "$DB_HOST" 5432; do sleep 2; done; exec /server'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/casdoor-or-just-updated-sso-and-oidc-ide)
