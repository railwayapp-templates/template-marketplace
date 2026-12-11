# Deploy Encrypted PostgreSQL Backups on Railway

Scheduled, client-side encrypted PostgreSQL backups: S3-compatible or GCS.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/encrypted-postgresql-backups)

## About

Encrypted PostgreSQL Backups is a scheduled Railway service that creates client-side encrypted logical backups of PostgreSQL and stores them in a private Railway Bucket, any S3-compatible storage, or Google Cloud Storage. It includes verification manifests, configurable retention, and hybrid post-quantum age encryption (ML-KEM-768 + X25519).

Deploying this template provisions a private Railway Bucket and a cron service that runs once a day at 00:00 UTC. The service connects to the PostgreSQL database you specify, streams a logical dump through age encryption, and uploads the encrypted dump plus a manifest to the bucket. You provide the public age recipient; the private identity stays offline. The template does not include or manage a database. After each successful run it applies retention, keeping the configured number of recent backups. Verification and restore are performed with the CLI using the matching private identity.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Backup Cron | [PChaparro/postgres-backups](https://github.com/PChaparro/postgres-backups) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PG_IMAGE` | docker.io/library/postgres:18-trixie@sha256:64c8b0d31e4ab6ea665e8426ea406a94bf52de3c05b3a4a8bf713704eefa9328 | Pinned PostgreSQL base image providing the client tools. Must match PG_MAJOR and use the corresponding postgres:16/17/18-trixie image. |
| `PG_MAJOR` | 18 | PostgreSQL client major version. Allowed values in this release: 16, 17, 18. Must match PG_IMAGE. |
| `LOG_LEVEL` | info | Log verbosity. Allowed values: debug, info, warn, error. |
| `ENCRYPTION` | ml-kem-768-x25519 | Encryption algorithm. Allowed values: ml-kem-768-x25519, x25519. Selects which recipient variable is required. |
| `LOG_FORMAT` | json | Log output format. Allowed values: json, text. |
| `COMPRESSION` | gzip | Compression applied before encryption. Allowed values: gzip, zstd, none. |
| `ENVIRONMENT` | production | Runtime mode. Allowed values: development, production, test.  |
| `RUN_TIMEOUT` | 1h | Maximum duration of a backup run. Use a positive Go duration, for example 30m or 6h. |
| `DATABASE_URL` | - | PostgreSQL connection URL used as the backup source. Example: ${{db.DATABASE_URL}}?sslmode=require. sslmode=required is needed by default (ALLOW_INSECURE_TRANSPORT is not set to true). |
| `RETENTION_DAYS` | 30 | Maximum age in days for retained backups. Allowed values: integers from 1 to 36500. |
| `INCLUDE_GLOBALS` | false | Include PostgreSQL globals such as roles and tablespaces. Allowed values: true, false. |
| `STORAGE_TARGETS` | - | S3-compatible targets as compact JSON. version must be 1; role must be primary or replica (exactly one primary); provider must be s3; force_path_style must be true or false. Defaults to the included Railway Bucket. |
| `RETENTION_DRY_RUN` | false | Log retention decisions without deleting objects. Allowed values: true, false. |
| `RETENTION_ENABLED` | true | Delete old committed backups after each successful run. Allowed values: true, false. |
| `X25519_RECIPIENTS` | - | age public recipient for x25519. Required when ENCRYPTION=x25519; leave empty when using ml-kem-768-x25519. Never paste the private identity here. |
| `RETENTION_MIN_COUNT` | 7 | Minimum number of recent complete backups to keep. Allowed values: integers greater than or equal to 1. |
| `ALLOW_INSECURE_TRANSPORT` | false | Permit http storage endpoints and PostgreSQL sslmode values below require. Allowed values: true, false. |
| `ML_KEM_768_X25519_RECIPIENTS` | - | age public recipient for ml-kem-768-x25519. Required when ENCRYPTION=ml-kem-768-x25519; leave empty when using x25519. Never paste the private identity here. |

## Configuration

- **Start command:** `/usr/local/bin/postgres-backups backup`

**Category:** Storage · **Languages:** Go, Dockerfile, Makefile

[View on Railway →](https://railway.com/deploy/encrypted-postgresql-backups)
