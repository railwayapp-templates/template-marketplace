# Deploy Keycloak on Railway

Single sign-on and identity on Postgres 17, admin created on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keycloak-sso)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/keycloak-sso?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=keycloak-sso)

[Keycloak](https://www.keycloak.org/) is the open-source identity and access management server from the Cloud Native Computing Foundation. It adds single sign-on to your apps over OpenID Connect, OAuth 2.0 and SAML 2.0, with user federation (LDAP, Active Directory), social and enterprise login, two-factor authentication, passkeys, fine-grained authorization and a full admin console. This template runs Keycloak 26.8.2 in production mode on its own Postgres 17 and creates the admin account on first boot.

The stack is two services: Keycloak and Postgres.

- **Upstream's image, pinned and pre-built.** Keycloak runs the official `quay.io/keycloak/keycloak` image at a fixed release (26.8.2), not `latest`. The wrapper ([source](https://github.com/two-workspaces/keycloak)) runs Keycloak's own build step for Postgres at image build time, so every boot is `start --optimized` and takes about ten seconds.
- **Production mode behind Railway's TLS.** Keycloak trusts Railway's forwarded headers and uses your Railway domain as its hostname, so tokens, redirects and the login pages all carry the right `https://` URL.
- **Admin on first boot.** The master realm admin is created from `KC_BOOTSTRAP_ADMIN_USERNAME` and the generated `KC_BOOTSTRAP_ADMIN_PASSWORD`, so the public URL never shows an open setup page.
- **Single node, no clustering noise.** Keycloak runs with its local cache, so a redeploy doesn't try to form a cluster with the container it replaces.
- **Bounded memory.** The JVM heap is capped at 768 MB and handed back when idle. Keycloak idles at about 470 MB of RAM and Postgres at about 115 MB, so use the Hobby plan or higher.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Keycloak | [two-workspaces/keycloak](https://github.com/two-workspaces/keycloak) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Keycloak | 8080 | HTTP port Railway routes to - leave as is. |
| `KC_DB_URL` | Keycloak | - | Postgres JDBC URL (private network) |
| `KC_HOSTNAME` | Keycloak | - | Public URL Keycloak puts in tokens and redirects. Change it if you add a custom domain. |
| `KC_HTTP_PORT` | Keycloak | 8080 | HTTP port - leave as is. |
| `KC_DB_PASSWORD` | Keycloak | (secret) | Postgres password |
| `KC_DB_USERNAME` | Keycloak | (secret) | Postgres user |
| `KC_HTTP_ENABLED` | Keycloak | true | Plain HTTP behind Railway's TLS proxy - leave as is. |
| `KC_PROXY_HEADERS` | Keycloak | xforwarded | Trust Railway's X-Forwarded-* headers (TLS ends at Railway's edge) - leave as is. |
| `JAVA_OPTS_KC_HEAP` | Keycloak | -Xms64m -Xmx768m -XX:MaxHeapFreeRatio=20 -XX:MinHeapFreeRatio=10 -XX:G1PeriodicGCInterval=60000 | JVM heap: capped at 768 MB and handed back when idle. Raise -Xmx for many realms or heavy traffic. |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | Keycloak | (secret) | Bootstrap admin password, generated at deploy time and used on the first boot only. |
| `KC_BOOTSTRAP_ADMIN_USERNAME` | Keycloak | (secret) | Username of the bootstrap admin in the master realm, created on the first boot only. |
| `POSTGRES_DB` | Postgres | keycloak | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/realms/master/.well-known/openid-configuration`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Authentication · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/keycloak-sso)
