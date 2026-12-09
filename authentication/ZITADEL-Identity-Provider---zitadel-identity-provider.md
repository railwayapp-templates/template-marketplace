# Deploy ZITADEL Identity Provider on Railway

Deploy and Host ZITADEL Identity Provider with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zitadel-identity-provider)

## About

ZITADEL is an open-source identity and access management platform: OAuth 2.0, OpenID Connect and SAML,
single sign-on, MFA and passkeys, multi-tenant organizations, roles and service accounts. This template
runs the official, unmodified ZITADEL v4 images behind a hardened gateway, with Railway Postgres, Redis
and a Storage Bucket for encrypted backups.

The template deploys ZITADEL's API and Management Console, the Login V2 UI, a Caddy gateway (the only
public service), Railway PostgreSQL 18, Railway Redis as cache, a scheduled backup job and an optional
HTTPS email worker for plans without outbound SMTP. Secrets (master key, database and admin passwords,
session secret) are generated per deployment. You only provide your admin email and three keys created
with `scripts/generate-keys.sh`: a key pair for the login and a backup encryption public key, so the
backup decryption key never lives on Railway. Secure defaults: no self-registration, MFA required,
lockout, 12+ character passwords, 1-hour tokens, org domains verified by DNS.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| notify | [synapsbranch-ux/idp_zitadel_setup](https://github.com/synapsbranch-ux/idp_zitadel_setup) (root: /services/notify) | Worker |
| zitadel | [synapsbranch-ux/idp_zitadel_setup](https://github.com/synapsbranch-ux/idp_zitadel_setup) (root: /services/zitadel) | Worker |
| login | [synapsbranch-ux/idp_zitadel_setup](https://github.com/synapsbranch-ux/idp_zitadel_setup) (root: /services/login) | Worker |
| gateway | [synapsbranch-ux/idp_zitadel_setup](https://github.com/synapsbranch-ux/idp_zitadel_setup) (root: /services/gateway) | Web service |
| Redis | `redis:8.2` | Database |
| backup | [synapsbranch-ux/idp_zitadel_setup](https://github.com/synapsbranch-ux/idp_zitadel_setup) (root: /services/backup) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `IDP_ADMIN_EMAIL` | zitadel | - | Email and login name of the first instance administrator. Initial password: IDP_ADMIN_INITIAL_PASSWORD on this service (change + MFA enforced at first sign-in). |
| `LOGIN_CLIENT_PUBLIC_KEY` | zitadel | (secret) | Login V2 public key (base64 PEM) printed by scripts/generate-keys.sh; pairs with SYSTEM_USER_PRIVATE_KEY on the login service. |
| `IDP_ADMIN_INITIAL_PASSWORD` | zitadel | (secret) | - |
| `ZITADEL_DATABASE_POSTGRES_USER_PASSWORD` | zitadel | (secret) | - |
| `ZITADEL_DATABASE_POSTGRES_ADMIN_PASSWORD` | zitadel | (secret) | - |
| `ZITADEL_DATABASE_POSTGRES_ADMIN_USERNAME` | zitadel | (secret) | - |
| `ZITADEL_FIRSTINSTANCE_ORG_HUMAN_PASSWORD` | zitadel | (secret) | - |
| `ZITADEL_FIRSTINSTANCE_ORG_HUMAN_USERNAME` | zitadel | (secret) | - |
| `SYSTEM_USER_PRIVATE_KEY` | login | - | Login V2 private key (base64 PEM) printed by scripts/generate-keys.sh for THIS deployment. Seal it after deploying; it can grant instance roles. |
| `ZITADEL_SESSION_COOKIE_SECRET` | login | (secret) | - |
| `LOGIN_UPSTREAM` | gateway | (secret) | - |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `BACKUP_AGE_RECIPIENT` | backup | - | Public age key (age1...) printed by scripts/generate-keys.sh. Backups are encrypted to it; keep the matching identity file offline, never in Railway. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | backup | (secret) | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Healthcheck:** `/healthz`
- **Healthcheck:** `/debug/ready`
- **Healthcheck:** `/ui/v2/login/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Authentication · **Languages:** Go, JavaScript, Shell, Dockerfile, Makefile

[View on Railway →](https://railway.com/deploy/zitadel-identity-provider)
