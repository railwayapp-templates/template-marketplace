# Deploy Lightdash BI on Railway

Self-hosted Lightdash BI with PostgreSQL and object storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightdash-bi)

## About

Run Lightdash 3.551.0 with private PostgreSQL and Railway object storage, with the first administrator created for you.

[Lightdash](https://www.lightdash.com) ([source](https://github.com/lightdash/lightdash)) is an open-source business intelligence application built around dbt semantic models. This Railway template runs the application, its metadata database, and S3-compatible result storage as one private graph.

On first boot the template creates an administrator and an organization before the public port opens, so nobody can claim a fresh deployment. Sign in with `LIGHTDASH_ADMIN_EMAIL` (default `admin@lightdash.local`) and the generated `LIGHTDASH_ADMIN_PASSWORD` from the Lightdash service's variables. Sign-up without an invite stays closed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Lightdash PostgreSQL | `pgvector/pgvector:0.8.7-pg17-bookworm@sha256:b513c48566e4777cd3370451400000c78eda6a08131d68f4c31d4a76f27bd8fd` | Database |
| Lightdash | `lightdash/lightdash:3.551.0@sha256:2252598ef1abbd810c8470f309f37aaf34375b6c7d012be23a5bc83b2caed596` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Lightdash PostgreSQL | lightdash | - |
| `POSTGRES_USER` | Lightdash PostgreSQL | (secret) | - |
| `POSTGRES_PASSWORD` | Lightdash PostgreSQL | (secret) | Generated password for Lightdash metadata. |
| `PORT` | Lightdash | 8080 | - |
| `S3_BUCKET` | Lightdash | - | Railway Bucket for query results and file assets. |
| `TRUST_PROXY` | Lightdash | true | - |
| `S3_SECRET_KEY` | Lightdash | (secret) | - |
| `SECURE_COOKIES` | Lightdash | true | - |
| `HEADWAY_ENABLED` | Lightdash | false | - |
| `LIGHTDASH_SECRET` | Lightdash | (secret) | Generated session and encryption secret; never rotate it in place. |
| `SCHEDULER_ENABLED` | Lightdash | false | - |
| `S3_FORCE_PATH_STYLE` | Lightdash | false | - |
| `LIGHTDASH_INSTALL_ID` | Lightdash | railway-template | - |
| `LIGHTDASH_ADMIN_EMAIL` | Lightdash | admin@lightdash.local | Sign-in email of the administrator created on first boot. |
| `LIGHTDASH_INSTALL_TYPE` | Lightdash | docker_image | - |
| `LIGHTDASH_ADMIN_PASSWORD` | Lightdash | (secret) | Generated password of that administrator; read it here to sign in. |
| `LIGHTDASH_ORGANIZATION_NAME` | Lightdash | Lightdash | Name of the organization created on first boot. |
| `RUDDERSTACK_ANALYTICS_DISABLED` | Lightdash | true | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec "umask 077; mkdir -p /tmp/lightdash-template; rm -f /tmp/lightdash-template/lightdash-bootstrap.cjs /tmp/lightdash-template/lightdash-start.sh; printf %s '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' | base64 -d | gunzip >/tmp/lightdash-template/lightdash-bootstrap.cjs; printf %s 'H4sIAAAAAAACA3WSb2/aMBDG3/tTPHXR2kqE0L0EsSlbWBsJaAVU1VRVyMTX5trgZLZDqVa++5RA6aRpr3w+3+/x/Ts+CpdsQpeJY4z4MfNauQxpYbxiQxZkvH3F6XQYxeNhGz+SSZxMLmadlT7rQZPlNWGWzIeLm+moDVsZ+IzEMZZF4Z23qoRyUKitkjTSjHPdrmMMaENpbYFX6pF2P5UFG48X9llR+b2U0is2KJVzL4XVYANlXkFmzbYwKzK+jeskxvmJA5s0rzTpjnDkEVAlNNuBbJ1qtkatCLLVlWdSpMrV9u/3zHvBVoKNAKTEG2Tmfel6YSjPBADwA+4QmJqYRsnoNvq5uL75Nkq+L+KrcZRMGvy+35TVADj0ZHDQ+g+7lXuCNmVh/QFsvA/cHP2+IKdSkWqElbOhKsuwVOmzeiQXLlX6TEYLU+imJs12G+bvowwOg+ikT07ikyhZD1pHopnNyTPnOYL5cDqu0ZL1VuLzl1DTOjRVnuPtDd5W1MeLYv8RcnDThj26J2gUkslcOK985QZd8Q+wf2l9FXe1f3fdSgT0C13c1yGN2l9vuySDD/VmZcisEVQYJReX8ziaXS6ieJxMFtfRbHZ7NY2hq9UyYMMeQbDrV73hpS108LFjHZeh6Zhm50M2mjadJyf+AJgYguEPAwAA' | base64 -d | gunzip >/tmp/lightdash-template/lightdash-start.sh; exec /bin/sh /tmp/lightdash-template/lightdash-start.sh"`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/lightdash-bi)
