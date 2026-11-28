# Deploy Astrum Repository on Railway

Self-hosted artifact repository for Docker, npm, Maven and Cargo

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-astrum-repository)

## About

This template deploys Astrum Repository, an open-source Rust artifact repository for Docker, npm, Maven and Cargo, as two services: the Astrum app and a Postgres 16 database.

Astrum Repository is an MIT-licensed artifact repository written in Rust that hosts, proxies and groups packages for Docker and OCI, npm, Maven, Cargo, PyPI and other formats. Users, roles, tokens, cleanup tasks and an audit log are part of the same server. Keep one replica of each service because of the volumes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| astrum | `ghcr.io/onepush-dev/astrum-repository:20261111211020-bea3c1a` | Web service |
| astrum-db | `ghcr.io/onepush-dev/astrum-repository-db:16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ASTRUM_DATABASE_URL` | astrum | - | Postgres connection URL for Astrum's metadata, built from the astrum-db service |
| `ASTRUM_ADMIN_PASSWORD` | astrum | (secret) | Password for the built-in admin user, generated per deploy and applied on first boot only |
| `POSTGRES_PASSWORD` | astrum-db | (secret) | Password of the astrum Postgres user, generated per deploy |

## Configuration

- **Healthcheck:** `/service/rest/v1/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/astrum-data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-astrum-repository)
