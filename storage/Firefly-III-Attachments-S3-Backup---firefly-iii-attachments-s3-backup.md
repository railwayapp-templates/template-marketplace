# Deploy Firefly III Attachments S3 Backup on Railway

Daily backup of Firefly III receipts and attachments to a Railway bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firefly-iii-attachments-s3-backup)

## About

Firefly III Attachments S3 Backup is a small scheduled job that copies every receipt, invoice and file attached to your Firefly III transactions into an S3-compatible bucket. It pulls the original, decrypted files through the Firefly III API, only uploads what's new or changed, and writes an index so your backups still make sense without Firefly.

This template deploys a single cron service and a Railway Bucket. Once a day at 03:00 UTC the service starts, lists all attachments through the Firefly III REST API, downloads any new or changed files, uploads them to the bucket under `firefly-attachments/YYYY/MM/`, writes an `index.json` linking each file to its transaction, then exits. There's no web server and nothing runs between backups, so it costs very little. You only need to provide your Firefly III URL and a personal access token. The bucket credentials are wired up automatically, and failed runs retry once.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| firefly-attachments-backup | [jozefbonnar/firefly-attachments-s3-backup](https://github.com/jozefbonnar/firefly-attachments-s3-backup) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `S3_BUCKET` | - | Name of the bucket to store backups in. Linked automatically to the template's Railway Bucket. |
| `S3_PREFIX` | firefly-attachments | Folder inside the bucket where backups are stored. |
| `S3_REGION` | - | Bucket region. Linked automatically to the Railway Bucket. |
| `FIREFLY_PAT` | - | Firefly III personal access token. Create one in Firefly under Options → Profile → OAuth → Personal Access Tokens. |
| `FIREFLY_URL` | - | Base URL of your Firefly III instance, with no trailing slash. If Firefly runs in the same Railway project, use its private address, e.g. `http://${{firefly.RAILWAY_PRIVATE_DOMAIN}}:8080`. Otherwise use its public URL, e.g. `https://firefly.example.com`. |
| `S3_ENDPOINT` | - | S3 API endpoint for the bucket. Linked automatically to the Railway Bucket. |
| `S3_ACCESS_KEY_ID` | - | ccess key for the bucket. Linked automatically to the Railway Bucket. |
| `S3_FORCE_PATH_STYLE` | false | Leave as `false` for Railway buckets. Only set it to `true` for S3 providers that need path-style URLs, such as MinIO. |
| `S3_SECRET_ACCESS_KEY` | (secret) | Secret key for the bucket. Linked automatically to the Railway Bucket. |

**Category:** Storage · **Languages:** TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/firefly-iii-attachments-s3-backup)
