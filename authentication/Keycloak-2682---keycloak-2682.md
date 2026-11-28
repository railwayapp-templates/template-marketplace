# Deploy Keycloak 26.8.2 on Railway

Keycloak SSO server (Auth0 alternative): OIDC, SAML, MFA, LDAP on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keycloak-2682)

## About

Keycloak is the open-source identity and access management server from the CNCF. It gives your apps single sign-on (SSO) with OpenID Connect, OAuth 2.0 and SAML 2.0, user registration and login pages, social login (Google, GitHub, Microsoft), LDAP and Active Directory federation, two-factor authentication and fine-grained roles. It is a self-hosted alternative to Auth0, Okta and AWS Cognito.

This template runs the official `quay.io/keycloak/keycloak` image, pinned to 26.8.2, in production mode (`kc.sh start`) with PostgreSQL 17 on a volume. Keycloak sits behind Railway's HTTPS edge: it serves HTTP on port 8080, trusts Railway's `X-Forwarded-*` headers and builds every URL from your public domain, so tokens, redirects and the admin console work without extra setup. The first admin is created on the first start with a generated password, so nobody else can take over your instance. Postgres has no public endpoint. The JVM heap is capped for a small service, and Railway's healthcheck uses Keycloak's own readiness endpoint (`/health/ready`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Keycloak | `quay.io/keycloak/keycloak:26.8.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Keycloak | 8080 | Port Railway routes the public domain to |
| `KC_DB` | Keycloak | postgres | Database vendor |
| `KC_CACHE` | Keycloak | local | local: single-node caches (no cluster discovery). Set ispn only if you run several replicas |
| `KC_DB_URL` | Keycloak | - | JDBC URL of Postgres (private network) |
| `KC_HOSTNAME` | Keycloak | - | Public URL of Keycloak, used in tokens and redirects. Change it when you add a custom domain |
| `KC_HTTP_PORT` | Keycloak | 8080 | HTTP port Keycloak listens on |
| `KC_DB_PASSWORD` | Keycloak | (secret) | Postgres password |
| `KC_DB_USERNAME` | Keycloak | (secret) | Postgres user |
| `KC_HTTP_ENABLED` | Keycloak | true | Serve plain HTTP on port 8080; Railway's edge terminates TLS |
| `KC_PROXY_HEADERS` | Keycloak | xforwarded | Trust X-Forwarded-* headers from Railway's proxy |
| `JAVA_OPTS_KC_HEAP` | Keycloak | -Xms128m -Xmx768m | JVM heap limits. Raise -Xmx for many users or realms |
| `KC_HEALTH_ENABLED` | Keycloak | true | Enable the /health endpoints |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | Keycloak | (secret) | Password of the first admin (generated). Read it here after deploy |
| `KC_BOOTSTRAP_ADMIN_USERNAME` | Keycloak | (secret) | Username of the first admin in the master realm, created on the first start |
| `KC_HTTP_MANAGEMENT_HEALTH_ENABLED` | Keycloak | false | false serves /health on the main port 8080, where Railway's healthcheck can reach it |
| `POSTGRES_DB` | Postgres | keycloak | Database name (realms, users, clients, sessions) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Start command:** `/opt/keycloak/bin/kc.sh start`
- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/keycloak-2682)
