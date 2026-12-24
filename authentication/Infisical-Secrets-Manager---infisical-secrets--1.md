# Deploy Infisical Secrets Manager on Railway

Open-source secrets manager: self-hosted Vault and Doppler alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/infisical-secrets--1)

## About

Infisical is an open-source secrets manager. It keeps API keys, database passwords and other credentials in one place, and your apps fetch them when they need them.

This template runs the official Infisical image with Postgres and Redis, connected over Railway's private network. Encryption keys and passwords are generated for you, and a setup token stops anyone else from claiming the admin account. In testing, Infisical used about 1.4 GB of memory after its first start and settled at about 0.9 GB. Infisical recommends 4 GB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Infisical | `infisical/infisical:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private domain name of the Redis service. |
| `REDISPORT` | Redis | 6379 | Redis port. |
| `REDISUSER` | Redis | default | Redis user. |
| `REDIS_URL` | Redis | - | Connection URL for other services in the project. |
| `REDISPASSWORD` | Redis | (secret) | Redis password, used for the Data panel. |
| `REDIS_PASSWORD` | Redis | (secret) | Password for Redis. |
| `POSTGRES_DB` | Postgres | railway | Database created on first start. |
| `DATABASE_URL` | Postgres | - | Connection URL for other services in the project. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the Postgres user. |
| `HOST` | Infisical | :: | Listens on IPv4 and IPv6. |
| `PORT` | Infisical | 8080 | Port Infisical listens on. |
| `SITE_URL` | Infisical | - | Public URL. Update it if you add a custom domain. |
| `REDIS_URL` | Infisical | - | Redis connection over the private network. |
| `AUTH_SECRET` | Infisical | (secret) | Signs login sessions. Changing it signs everyone out. |
| `HTTPS_ENABLED` | Infisical | true | Marks cookies as secure, since Railway serves the domain over HTTPS. |
| `ENCRYPTION_KEY` | Infisical | - | Encrypts every stored secret. Save a copy outside Railway and never change it. |
| `DB_CONNECTION_URI` | Infisical | - | Postgres connection over the private network. |
| `TELEMETRY_ENABLED` | Infisical | false | Turns off Infisical product telemetry. |
| `TRUSTED_PROXY_CIDRS` | Infisical | 100.64.0.0/10 | Trusts client IP headers only from Railway's proxy. |
| `INSTANCE_SETUP_TOKEN` | Infisical | (secret) | Paste this at /admin/signup to create the first admin account. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/infisical-secrets--1)
