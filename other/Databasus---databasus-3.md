# Deploy Databasus on Railway

Deploy Databasus on Railway to schedule database backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/databasus-3)

## About

Databasus is an open-source, self-hosted platform for backing up and restoring PostgreSQL, MySQL, MariaDB, and MongoDB databases. Its web interface lets you manage backup schedules, retention policies, storage destinations, and notifications from one place. You can store backups locally or send them to remote storage, such as an S3-compatible bucket.

Deploy Databasus on Railway as a single service using the official Docker image, which includes the internal PostgreSQL instance used to store application settings and backup metadata. Attach a persistent volume at `/databasus-data` to preserve this state across redeployments. Set `PORT=4005`, configure `/api/v1/system/version` as the deployment healthcheck, and keep Railway Serverless disabled so scheduled backups can run while the dashboard is idle. Once the service is live, open the dashboard over HTTPS to configure your source databases and backup destinations. For production, use remote storage and test a restore to a separate database before relying on scheduled backups.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Databasus-railway | [Pluma-Negra/databasus-railway](https://github.com/Pluma-Negra/databasus-railway) | Database |

## Configuration

- **Volume:** `/databasus-data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/databasus-3)
