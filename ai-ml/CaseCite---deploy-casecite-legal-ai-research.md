# Deploy CaseCite on Railway

Self-hosted legal RAG for caselaw research and document review

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-casecite-legal-ai-research)

## About

CaseCite is a source-available legal research platform you self-host.

This template runs CaseCite as three Railway services: the app, a private Postgres database, and a private Redis instance. It has no separate Caddy service; the app's public domain targets port 80, and nginx inside the app also listens on 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CaseCite | `ghcr.io/onepush-dev/casecite:1.3.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | CaseCite | - | URL of the bundled Redis (noeviction) used for rate limits, lockouts and revoked-token markers. |
| `SECRET_KEY` | CaseCite | (secret) | Generated 64-hex key that signs JWTs and sessions; changing it signs everyone out. |
| `CORS_ORIGINS` | CaseCite | - | Browser origins allowed to call the API; your Railway domain over HTTPS. |
| `DATABASE_URL` | CaseCite | - | Async SQLAlchemy URL of the bundled Postgres over Railway's private network. |
| `FRONTEND_URL` | CaseCite | - | Public URL used in password-reset and invitation links. |
| `ALLOWED_HOSTS` | CaseCite | - | Hostnames the app accepts (TrustedHost); your Railway domain, add custom domains comma-separated. |
| `AUDIT_HMAC_KEY` | CaseCite | - | Generated 64-hex key for the tamper-evident audit-log HMAC chain. |
| `ENCRYPTION_SALT` | CaseCite | - | Generated 32-hex salt for deriving keys that encrypt stored user secrets; keep it stable. |
| `REGISTRATION_BOOTSTRAP_TOKEN` | CaseCite | (secret) | Generated token required to register the first (admin) account, so nobody else can claim the instance. |
| `DATABASE_URL` | Postgres | - | Plain postgresql:// connection URL (private network, database postgres). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated password for the postgres superuser. |
| `REDISHOST` | Redis | - | Private hostname of the Redis service. |
| `REDIS_URL` | Redis | - | redis:// connection URL over the private network. |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD (legacy name). |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password for the Redis default user. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-casecite-legal-ai-research)
