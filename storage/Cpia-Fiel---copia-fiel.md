# Deploy Cópia Fiel on Railway

Daily Postgres backups to S3, encrypted with age and proven to restore

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/copia-fiel)

## About

Cópia Fiel backs up a Railway PostgreSQL database to Cloudflare R2, Backblaze B2, AWS S3 or any other S3-compatible storage, once a day. Every run restores the dump into a temporary Postgres inside the container and compares the row count of each table with the source before calling the backup good. The file is encrypted with an age public key, so the bucket only ever holds ciphertext.

The template adds one cron service, `copiafiel`, to a project that already has a PostgreSQL database. It runs the image `ghcr.io/ryanvmorais/copiafiel:pg18` every day at 03:00 UTC: it checks the server's major, takes the dump with `pg_dump`, proves it restores, encrypts it and uploads it with a unique name. It never reads, lists or deletes the bucket, so the credential only needs to write. The service follows the `pg18` tag through Railway's image auto updates, and a run that fails shows in Cron Runs with a non-zero exit code.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| copiafiel | `ghcr.io/ryanvmorais/copiafiel:pg18` | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `S3_BUCKET` | - | The bucket name |
| `S3_PREFIX` | - | A folder in the bucket, ending in /, such as production/; it goes into the name as given, and is empty by default |
| `S3_REGION` | auto | The bucket's region; auto by default, R2's value. B2 and AWS need the real region |
| `S3_ENDPOINT` | - | The S3 endpoint: `https://<account>.r2.cloudflarestorage.com` (R2), `https://s3.<region>.backblazeb2.com` (B2), `https://s3.<region>.amazonaws.com` (AWS) |
| `DATABASE_URL` | - | Write `${{Postgres.DATABASE_URL}}`, a reference to your PostgreSQL service; replace Postgres with the service's name if yours differs |
| `AGE_RECIPIENTS` | - | One or more age public keys, age1..., separated by spaces, commas or line breaks |
| `S3_ACCESS_KEY_ID` | - | The credential's access key |
| `S3_SECRET_ACCESS_KEY` | (secret) | The credential's secret key |

**Category:** Storage

[View on Railway →](https://railway.com/deploy/copia-fiel)
