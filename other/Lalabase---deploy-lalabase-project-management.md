# Deploy Lalabase on Railway

Self-hosted project management and client portal for agencies

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-lalabase-project-management)

## About

This template deploys self-hosted Lalabase on Railway in one click: tickets, time tracking and a client portal you control.

Lalabase is open-source agency project management software, licensed under AGPL-3.0-only. This is independent community packaging of the unmodified release image, not an official distribution. Lalabase is a registered trademark of gboyke solutions UG.

The template starts three services: the Lalabase Rails app with a volume at /rails/storage, a pgvector Postgres 17 database with its own volume, and a password-protected Valkey cache without persistence.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Valkey | `ghcr.io/onepush-dev/lalabase-valkey:8` | Database |
| lalabase | `ghcr.io/onepush-dev/lalabase:2026.11.0` | Web service |
| Postgres | `ghcr.io/onepush-dev/lalabase-postgres:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Valkey | (secret) | Password protecting the private Valkey cache (generated per deploy) |
| `REDIS_URL` | lalabase | - | Connection string to the bundled Valkey for cache and Action Cable |
| `DATABASE_URL` | lalabase | - | Connection string to the bundled pgvector Postgres over the private network |
| `LALABASE_HOST` | lalabase | - | Public hostname used for links in emails and allowed hosts (Railway domain) |
| `SECRET_KEY_BASE` | lalabase | (secret) | Rails secret that signs sessions and cookies (128 hex chars, generated) |
| `LALABASE_ADMIN_PASSWORD` | lalabase | (secret) | Password for the instance admin admin@example.com, sign in at /admin |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | lalabase | - | Key for encrypted database fields; never change after first boot |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | lalabase | - | Key for searchable encrypted fields; never change after first boot |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | lalabase | - | Salt for encryption key derivation; never change after first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the lalabase database user (generated per deploy) |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-lalabase-project-management)
