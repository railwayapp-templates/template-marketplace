# Deploy Postgres S3 Backups with Cleanup on Railway

PostgreSQL backups, configurable cleanup and S3 storage with tracing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgres-s3-backups-with-cleanup)

## About

Back up an existing PostgreSQL database to S3-compatible storage with two
independent, versioned Go applications and a dedicated Railway bucket.

- **Backup CRON** streams a PostgreSQL dump through parallel gzip compression to
  S3 multipart uploads. Image:
  `ghcr.io/maxstue/postgres-s3-backups-cleanup-backup:2026.11.0`.
- **Backup Cleanup** previews or deletes expired backups while preserving a
  configurable minimum. Image:
  `ghcr.io/maxstue/postgres-s3-backups-cleanup-cleanup:2026.11.0`.
- **Bucket** provides dedicated S3-compatible object storage, automatically wired
  to both services with generated credential references.

The public images support Linux amd64 and arm64. No GitHub source connection,
repository fork, registry login, or build configuration is required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Backup Cleanup | `ghcr.io/maxstue/postgres-s3-backups-cleanup-cleanup:2026.11.0` | Database |
| Backup CRON | `ghcr.io/maxstue/postgres-s3-backups-cleanup-backup:2026.11.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `BUCKET` | Backup Cleanup | - | Dedicated bucket shared with Backup CRON. |
| `REGION` | Backup Cleanup | auto | S3-compatible bucket region. |
| `DRY_RUN` | Backup Cleanup | true | Preview only. Set false after reviewing logs to enable deletion. |
| `ENDPOINT` | Backup Cleanup | - | S3-compatible bucket endpoint. |
| `KEEP_MIN` | Backup Cleanup | 1 | Always preserve this many newest backups, even when expired. |
| `ACCESS_KEY_ID` | Backup Cleanup | - | Generated access key for the backup bucket. |
| `RETENTION_DAYS` | Backup Cleanup | 183 | Delete backups older than this many days; positive integer. |
| `SECRET_ACCESS_KEY` | Backup Cleanup | (secret) | Generated secret for the backup bucket. |
| `AWS_S3_FORCE_PATH_STYLE` | Backup Cleanup | true | Use path-style S3 addressing. |
| `AWS_S3_BUCKET` | Backup CRON | - | Dedicated backup bucket shared with Cleanup. |
| `AWS_S3_REGION` | Backup CRON | auto | Region required by the S3 provider. |
| `RUN_ON_STARTUP` | Backup CRON | true | Run once and exit. Native Railway Cron controls scheduling. |
| `AWS_S3_ENDPOINT` | Backup CRON | - | Optional custom S3-compatible endpoint. |
| `GZIP_CONCURRENCY` | Backup CRON | 20 | Positive number of gzip workers; more workers use more memory. |
| `AWS_ACCESS_KEY_ID` | Backup CRON | - | Generated bucket access key reference. |
| `OTEL_LOGS_EXPORTER` | Backup CRON | none | Logs are written to stdout/stderr for Railway. |
| `UPLOAD_CONCURRENCY` | Backup CRON | 20 | Positive number of S3 upload workers; more workers use more memory. |
| `BACKUP_DATABASE_URL` | Backup CRON | - | Required PostgreSQL connection URL; use the existing database service DATABASE_URL reference. |
| `AWS_SECRET_ACCESS_KEY` | Backup CRON | (secret) | Generated bucket secret reference. |
| `OTEL_METRICS_EXPORTER` | Backup CRON | none | This job exports traces only. |
| `AWS_S3_FORCE_PATH_STYLE` | Backup CRON | true | Path-style addressing for the Railway bucket. |

**Category:** Automation

[View on Railway →](https://railway.com/deploy/postgres-s3-backups-with-cleanup)
