# Deploy Keycloak | (Just Updated) Self Hosted Auth0 Alternative, SSO and OIDC Provider on Railway

Keycloak SSO and OIDC identity provider with Postgres, admin login seeded.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keycloak-or-just-updated-auth0-alternati)

## About

Keycloak is the open source identity and access management server behind Red Hat SSO, a self hosted Auth0, Okta and Clerk alternative you run yourself. It gives your applications OpenID Connect and SAML single sign-on, user login pages, multi-factor authentication, social and enterprise identity brokering, LDAP and Active Directory federation, fine-grained authorization and a full admin console and REST API. This template deploys Keycloak 26 with a PostgreSQL database, and, the part that is easy to get wrong, an administrator account that actually exists on the first boot. The deploy form has no fields to fill.

Keycloak keeps every realm, client, user and credential in a relational database, so a production deployment is the server plus PostgreSQL. It is a Quarkus application: the stock container re-runs its build step on every start unless the image was built ahead of time, and it needs to be told the public hostname it is reached on, because every issuer URL, redirect URI and back-channel URL it hands to your applications is derived from that value. This template runs two services: **keycloak**, the wrapper image `ghcr.io/bon5co/keycloak-railway:26`, built ahead of time on the newest Keycloak 26 release and rebuilt weekly; and **postgres**, `postgres:18-alpine`, with a volume at `/var/lib/postgresql`. PostgreSQL 18 is the newest version Keycloak's database documentation lists as supported (18.x, 17.x, 16.x, 15.x and 14.x).

There is one further trap that is specific to Keycloak: **it has no HTTP setup route.** The administrator account is created once, at the moment the master realm is bootstrapped, from environment variables. If a deploy starts without them, the server comes up completely healthy, it serves the OIDC discovery document, it answers `/realms/master`, the platform reports a successful deployment, and there is no page anywhere that lets you create the first administrator. This template refuses to start without an administrator password rather than handing you a running server you cannot administer, and it generates one for you so there is nothing to fill in.

It also builds the Quarkus image ahead of time with the PostgreSQL driver, health and metrics baked in, so the container starts optimized instead of augmenting itself on every deploy, and it derives the public hostname and proxy headers from the deployment itself. The image follows one major line, so an upgrade never crosses to Keycloak 27 on its own.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `keycloak` service); the admin console is at `/admin`
- Private URL: `http://keycloak.railway.internal:8080`
- Credentials: the variable `KEYCLOAK_ADMIN_PASSWORD` on the `keycloak` service; the administrator user name is `admin` (add a `KEYCLOAK_ADMIN_USER` variable to change it)
- Auth: OAuth2 password grant against the master realm. `POST /realms/master/protocol/openid-connect/token` with `grant_type=password`, `client_id=admin-cli`, `username` and `password` returns an `access_token`; send it as `Authorization: Bearer TOKEN` to the Admin REST API under `/admin`
- Health: `GET /realms/master` returns 200 without credentials
- Refusals: creating a realm with no token is refused, `write without key: 401`; anonymous client registration is refused, `public signup: 403`; and the master realm's user self-registration page answers `Registration not allowed`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:18-alpine` | Database |
| keycloak | `ghcr.io/bon5co/keycloak-railway:26` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `KC_DB_PASSWORD` | keycloak | (secret) |
| `KEYCLOAK_ADMIN_PASSWORD` | keycloak | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/realms/master`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/keycloak-or-just-updated-auth0-alternati)
