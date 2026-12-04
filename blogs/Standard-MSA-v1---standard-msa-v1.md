# Deploy Standard-MSA v1 on Railway

Manages the "Master Service Level" agreements for MSPs HIPAA, Privacy, BAA

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/standard-msa-v1)

## About

Standard-MSA is a self-hosted agreement manager for MSPs that deploys to Railway in one click. During setup, the MSP enters its brand and contact details: name, website, address, phone, email and county. Every agreement then fills those in automatically, so nothing is hard-coded to one company.

It ships with starter agreements: an MSA, a HIPAA BAA and Website Terms of Use. The MSP edits a draft and publishes it, and each published version gets its own ID and history. A public /legal page lists the current agreements with PDF downloads, and the MSP can embed that list on its own website with a snippet the tool generates.

Runs in a self hosted environment. Agreements can be emailed to clients through SMTP, SMTP2GO or SendGrid, each with its own tracked link. The MSA sends report shows when each one was sent, opened, clicked, viewed, accepted or declined, with IP and browser details as evidence.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Standard-MSA | [Standard-Computer/Standard-MSA](https://github.com/Standard-Computer/Standard-MSA) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `CRON_SECRET` | (secret) | Random Secret |
| `APP_BASE_URL` | - | Application URL |
| `DATABASE_URL` | file:/app/data/standard-msa.db | Database URL |
| `SMTP_PASSWORD` | (secret) | SMTP Email Password |
| `SMTP2GO_API_KEY` | (secret) | SMTP2Go API key - Send email  |
| `SENDGRID_API_KEY` | (secret) | SendGrid API to send email |
| `VISIT_IP_HASH_SALT` | - | Random Salt |
| `EMAIL_WEBHOOK_SECRET` | (secret) | Webhook if receiving email |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Blogs · **Languages:** TypeScript, Dockerfile, CSS, Shell, JavaScript

[View on Railway →](https://railway.com/deploy/standard-msa-v1)
