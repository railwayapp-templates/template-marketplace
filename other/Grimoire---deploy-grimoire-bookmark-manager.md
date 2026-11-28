# Deploy Grimoire on Railway

Private bookmark manager with semantic search, behind a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-grimoire-bookmark-manager)

## About

This template deploys Grimoire, a local-first bookmark manager with imports, readable-content extraction and keyword plus semantic search, as independent community packaging of goniszewski/grimoire v1.4.0 (MIT). It is not affiliated with or endorsed by Grimoire.

Grimoire is MIT-licensed open-source software, and this template runs the upstream goniszewski/grimoire v1.4.0 image in your own Railway project, so your bookmark library lives in a volume you control rather than on a third-party service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| grimoire | `ghcr.io/onepush-dev/grimoire:1.4.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `CORS_ORIGINS` | - | Exact browser origin Grimoire trusts for writes; follows the Railway domain. Add a custom domain here (comma-separated) if you attach one |
| `GRIMOIRE_PASSWORD` | (secret) | Generated password for the basic-auth login in front of Grimoire (username admin); hashed with bcrypt at boot, never passed to the app |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-grimoire-bookmark-manager)
