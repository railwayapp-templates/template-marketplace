# Deploy Ideon on Railway

Notes, repos, tasks and files on one collaborative canvas

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-ideon-infinite-canvas-workspace)

## About

This template deploys Ideon, a self-hosted infinite-canvas workspace, as independent community packaging of 3xpyth0n/ideon v1.2.0 (AGPL-3.0). It is not affiliated with or endorsed by Ideon.

This template runs the unmodified upstream Ideon image, the AGPL-3.0 workspace from 3xpyth0n/ideon v1.2.0, with a small Railway layer of baked defaults.

Railway provisions both services, wires the private Postgres connection, generates SECRET_KEY and the database password, and runs the /api/health check.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ideon | `ghcr.io/onepush-dev/ideon:1.2.0` | Web service |
| postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_URL` | ideon | - | Public HTTPS address of Ideon (used for invitations and SSO redirects); follows the Railway domain |
| `DB_HOST` | ideon | - | Private network host of the postgres service |
| `DB_PASS` | ideon | - | Postgres password, referenced from the postgres service |
| `SECRET_KEY` | ideon | (secret) | Generated 64-char master key that signs session tokens and derives encryption keys; keep it stable (rotating it logs everyone out and makes encrypted data unreadable) |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated password of the postgres superuser; shared with ideon through DB_PASS |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-ideon-infinite-canvas-workspace)
