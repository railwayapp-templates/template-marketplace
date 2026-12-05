# Deploy Pocket ID on Railway

Passkey-only OIDC provider — self-host single sign-on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pocket-id-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/pocket-id-2?utm_campaign=pocket-id)

![Pocket ID sign-in page](https://raw.githubusercontent.com/INAPP-Mobile/pocket-id/main/assets/pocket-id-signin.png)

Pocket ID is a self-hosted OpenID Connect provider whose only login factor
is a passkey. No passwords to leak, phish, or reset — one small Go binary,
an embedded SQLite database, and under 50 MB of RAM at idle.

Self-hosting your identity provider keeps the credential that opens every
internal app on infrastructure you control, and passkeys make it
unphishable by construction.

- **Certified OIDC and OAuth 2.0** — discovery document, authorization code
  flow, refresh tokens, RS256 ID tokens and a published JWKS, with PKCE
  enforced when a client enables it.
- **Passkeys only** — Touch ID, Face ID, or a FIDO2 key is the whole login.
  There is no password database to protect.
- **Tiny footprint** — a ~30 MB image, under 50 MB of RAM at idle, versus
  300–600 MB for Authentik and 1–2 GB for Keycloak. No Postgres, no Redis,
  no worker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pocket-id | [INAPP-Mobile/pocket-id](https://github.com/INAPP-Mobile/pocket-id) | Web service |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Authentication · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/pocket-id-2)
