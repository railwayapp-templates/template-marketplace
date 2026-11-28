# Deploy Databasus on Railway

Self-hosted backup tool for Postgres, MySQL, MariaDB, and MongoDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/databasus-2)

## About

[Databasus](https://databasus.com/) is a free, open-source, self-hosted backup tool for PostgreSQL (primary), MySQL, MariaDB, and MongoDB — with scheduling, multi-storage destinations, notifications, restore verification, and Point-in-Time Recovery focused workflows.

This template runs Databasus `v3.63.0` on port 4005 with anonymous telemetry disabled. On first boot it creates an admin from `DATABASUS_ADMIN_EMAIL` / `DATABASUS_ADMIN_PASSWORD` and closes external registration. Re-open sign-up later in **Databasus settings → Allow sign up** if needed.

Metadata and the encryption key live in an embedded PostgreSQL 17 cluster on a volume at `/databasus-data`. A Railway Bucket (`databasus-backups`) supplies S3 credentials as `S3_*` variables for you to register as a storage destination in the UI.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| databasus | `sethumadhavank/databasus:v3.63.0-railway` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `S3_SECRET_ACCESS_KEY` | (secret) |
| `DATABASUS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/databasus-data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/databasus-2)
