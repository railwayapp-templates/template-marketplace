# Deploy pr-postgres-anonymizer on Railway

Seed every Railway PR environment with a masked copy of production Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pr-postgres-anonymizer)

## About

PR Postgres Anonymizer fills every Railway PR environment's Postgres with a masked copy of production. On deploy and then every night, the masker dumps production and masks emails, names, phones and addresses with PostgreSQL Anonymizer, then stores the dump in a Railway Bucket. Each new PR environment restores that dump. Reviewers see realistic data without any real customer records.

Railway PR environments copy your services, but their databases start empty. Copying production in is not safe, because preview URLs are public. This template adds two small services and a bucket next to your existing Postgres. The masker runs in production, once on deploy and then daily at 03:00 UTC. It runs `pg_dump`, loads the dump into a throwaway Postgres inside its own container, applies your masking rules and uploads the masked dump. Unmasked data never leaves that container. The seeder runs once when a PR environment is created. It downloads the masked dump and restores it into that PR environment's own Postgres, then exits. Strict mode refuses to publish while any column that looks like personal data has no masking rule.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| seeder | [AmitKulkarni23/pr-postgres-anonymizer](https://github.com/AmitKulkarni23/pr-postgres-anonymizer) | Worker |
| masker | [AmitKulkarni23/pr-postgres-anonymizer](https://github.com/AmitKulkarni23/pr-postgres-anonymizer) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `S3_BUCKET` | seeder | - | Leave empty on deploy. After deploy, run setup/link-seeder.sh (README, Setup step 3) to copy production's bucket here as a plain value. |
| `S3_REGION` | seeder | - | Leave empty on deploy. After deploy, run setup/link-seeder.sh (README, Setup step 3) to copy production's bucket here as a plain value. |
| `S3_ENDPOINT` | seeder | - | Leave empty on deploy. After deploy, run setup/link-seeder.sh (README, Setup step 3) to copy production's bucket here as a plain value. |
| `DATABASE_URL` | seeder | - | Database to fill, in PR environments only. Enter the same reference as the masker, for example ${{Postgres.DATABASE_URL}}. |
| `S3_ACCESS_KEY_ID` | seeder | - | Leave empty on deploy. After deploy, run setup/link-seeder.sh (README, Setup step 3) to copy production's bucket here as a plain value. |
| `S3_SECRET_ACCESS_KEY` | seeder | (secret) | Leave empty on deploy. After deploy, run setup/link-seeder.sh (README, Setup step 3) to copy production's bucket here as a plain value. |
| `S3_BUCKET` | masker | - | Bucket the masked dump is uploaded to. Set automatically from the template's bucket. |
| `S3_REGION` | masker | - | Bucket region. Set automatically from the template's bucket. |
| `S3_ENDPOINT` | masker | - | Bucket S3 endpoint. Set automatically from the template's bucket. |
| `MASKING_RULES` | masker | - | SECURITY LABEL FOR anon rules, one per column to mask (multiline SQL). See demo/rules.sql in the repo for an example. |
| `ALLOW_UNMASKED` | masker | - | Columns detection flags but that are not personal data, as schema.table.column, comma-separated. Leave empty unless strict mode lists one. |
| `S3_ACCESS_KEY_ID` | masker | - | Bucket access key ID. Set automatically from the template's bucket. |
| `SOURCE_DATABASE_URL` | masker | - | Production database to dump. Enter a reference to your Postgres service, for example ${{Postgres.DATABASE_URL}}. |
| `S3_SECRET_ACCESS_KEY` | masker | (secret) | Bucket secret access key. Set automatically from the template's bucket. |

## Configuration

- **Start command:** `/app/seed.sh`
- **Start command:** `/app/schedule.sh`

**Category:** Storage · **Languages:** Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/pr-postgres-anonymizer)
