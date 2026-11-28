# Deploy LinkAce on Railway

Self-hosted bookmark archive with tags, lists and link checks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-linkace-bookmark-archive)

## About

This template deploys LinkAce, a self-hosted bookmark archive with tags, lists and link checks, as independent community packaging of Kovah/LinkAce v2.6.3 (GPL-3.0). It is not affiliated with or endorsed by LinkAce or Kevin Woblick.

This template runs the unmodified upstream LinkAce v2.6.3 application, released under GPL-3.0, with Postgres in place of the upstream MariaDB default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| linkace | `ghcr.io/onepush-dev/linkace:v2.6.3@sha256:7529ef1ed38774df28b86835c878e7e83cced4d8ff65648ca076ad33c647c26a` | Web service |
| postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_KEY` | linkace | - | Generated Laravel encryption key (32 characters, turned into a valid base64 key at boot); keep it stable |
| `APP_URL` | linkace | - | Public HTTPS address used in links and notifications; update it if you add a custom domain |
| `DB_HOST` | linkace | - | Private hostname of the bundled Postgres service |
| `DB_PASSWORD` | linkace | (secret) | Password for the bundled Postgres, referenced from that service |
| `LINKACE_ADMIN_PASSWORD` | linkace | (secret) | Generated password for the first admin (admin@example.com); change it after you sign in |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated Postgres superuser password |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage/app`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-linkace-bookmark-archive)
