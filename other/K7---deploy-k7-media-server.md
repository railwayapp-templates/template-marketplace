# Deploy K7 on Railway

Self-host movies, music and TV with K7 and private Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-k7-media-server)

## About

This guide describes a third-party Railway template that packages K7, an open-source self-hosted media server for a small circle of family and friends.

K7 is a self-hosted media server for movies, TV series and music, licensed under AGPL-3.0.

This template packages the upstream 1.17.2 image through the onepush-dev packaging repository at https://github.com/onepush-dev/k7. The image wraps upstream K7 with a start wrapper and an optional dufs uploader; it is not an official image.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:18-alpine@sha256:10a5c69a83035ab5239f5620d708520e8b28f5aa1f2b20143e6024532edadfb5` | Database |
| K7 | `ghcr.io/onepush-dev/k7:1.17.2` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the postgres superuser (generated, 32 chars) |
| `Database__Server` | K7 | - | Private hostname of the bundled Postgres service |
| `K7_ADMIN_PASSWORD` | K7 | (secret) | Password of the first admin user (admin), set up automatically on first boot |
| `Database__Password` | K7 | (secret) | Password K7 uses to connect to Postgres (from the Postgres service) |
| `MEDIA_UPLOAD_PASSWORD` | K7 | (secret) | Password (user admin) for the optional media uploader on port 5000; remove to disable |
| `Security__ApiKeys__HashSecret` | K7 | (secret) | Secret mixed into API key hashes (generated, 64 chars); changing it invalidates API keys |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-k7-media-server)
