# Deploy Tinyauth on Railway

Lightweight login server, forward-auth and OIDC provider

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-tinyauth-auth-server)

## About

This template deploys Tinyauth, a small self-hosted login, forward-auth and OIDC server, as one Railway service with a persistent volume.

This template runs one service, Tinyauth, built from the unmodified upstream binary and packaged by an independent community maintainer.

This is independent community packaging of tinyauthapp/tinyauth v5.2.0. It is not affiliated with or endorsed by Tinyauth.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tinyauth | `ghcr.io/onepush-dev/tinyauth:v5.2.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TINYAUTH_APPURL` | - | Public URL of Tinyauth, used for redirects and cookies |
| `TINYAUTH_ADMIN_PASSWORD` | (secret) | Password for the first user 'admin', hashed at boot |

## Configuration

- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/deploy-tinyauth-auth-server)
