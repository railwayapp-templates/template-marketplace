# Deploy Lightdash BI on Railway

Self-hosted Lightdash BI with PostgreSQL and object storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightdash-bi)

## About

Run Lightdash 3.390.0 with private PostgreSQL and Railway object storage, with the first administrator created for you.

[Lightdash](https://www.lightdash.com) ([source](https://github.com/lightdash/lightdash)) is an open-source business intelligence application built around dbt semantic models. This Railway template runs the application, its metadata database, and S3-compatible result storage as one private graph.

On first boot the template creates an administrator and an organization before the public port opens, so nobody can claim a fresh deployment. Sign in with `LIGHTDASH_ADMIN_EMAIL` (default `admin@lightdash.local`) and the generated `LIGHTDASH_ADMIN_PASSWORD` from the Lightdash service's variables. Sign-up without an invite stays closed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Lightdash PostgreSQL | `pgvector/pgvector:pg17@sha256:7ae6051efd0e60444282c27c7e141af07f322ce033300e727a49c3dd11075e38` | Database |
| Lightdash | `lightdash/lightdash:3.390.0@sha256:5dace02c44962a97a0aae30dd1ea1e765c9940ef0374b6646822a65a445e3964` | Web service |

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
- **Start command:** `/bin/sh -ec "umask 077; mkdir -p /tmp/lightdash-template; rm -f /tmp/lightdash-template/lightdash-bootstrap.cjs /tmp/lightdash-template/lightdash-start.sh; printf %s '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' | base64 -d | gunzip >/tmp/lightdash-template/lightdash-bootstrap.cjs; printf %s 'H4sIAAAAAAACA3VSXW/aMBR996+4TdEoEsZ0jyA2ZQtrIwWKgKqaqgqZ2G3cEiezHaAa/PfdGAqTpj35+px7jn0/Li/YUmlmM3IJiXrJnOA2g7TQjistDUjtzDtcTYdhNBq24Uc8juLxzayTi1YPhDRqLWEWz4eL+2nSBlNpcJlEr2VROOsML4Fb4FBHpRSQZmol2nWOBrmVaR2ByvmLPLxUFko72CiXFZU7WnGRKw0lt3ZTGAEYc/2O6WtlCp2jrA2TOILrpkUuXVVCig6x0gGVFRHKDILGFR6a5xKCRjdoBSTlto5/f/y8R/cBiglAEMAOgsy50vYYC1oIAahneASqa8U0jJOH8Odicv8tib8vortRGI+9/Knvy/ICOPVkcPL6j3YfHBVyWxbGnYQefVb+6PeJtDwlqQBWWcOwl6zk6Ru2zbIlBlILogvha8JS92z1MUp6GkQnfbUBfCKlEoPGBfGzab6p1QrofDgd1VKksJDPX5iQa6YrpHY7HF0l+7Dhyp1TTrDcItxtgneIx3NiHXeVHXTJP4Ij0/hKHmv8cEWKyl/Qhac6xbv9xR0+Sc/ufmVw8kArSOKb23kUzm4XuJrxeDEJZ7OHu2kEosqXVGm0ovTQr3rDS1MIet6xDm6575hQ1jGlhdx2Xi35A5gYguEPAwAA' | base64 -d | gunzip >/tmp/lightdash-template/lightdash-start.sh; exec /bin/sh /tmp/lightdash-template/lightdash-start.sh"`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/lightdash-bi)
