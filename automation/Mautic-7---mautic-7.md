# Deploy Mautic 7 on Railway

Mautic 7 marketing automation: cron + worker, API email, MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mautic-7)

## About

Mautic is the leading open-source marketing automation platform: contacts, segments, email campaigns, landing pages, forms, lead scoring and tracking. A self-hosted alternative to HubSpot, ActiveCampaign or Mailchimp.

This template runs Mautic 7.2 (pinned) as three services from one image: web, cron and a queue worker, plus MariaDB. Settings saved in the UI reach cron and worker automatically, the cron schedule includes segment broadcasts, and HTTP API email transports (Amazon SES, Brevo, Mailgun, Postmark, Resend, SendGrid) are built in, so email works on Railway Hobby where SMTP is blocked. Mautic installs itself on first boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.4.13@sha256:a8992b5e5404d11e03c54a31d0c1bdea3fd116d283aa6d1a627551f29045309b` | Database |
| Mautic | [TalhaRamzan/railway-mautic-7](https://github.com/TalhaRamzan/railway-mautic-7) | Web service |
| Mautic Worker | [TalhaRamzan/railway-mautic-7](https://github.com/TalhaRamzan/railway-mautic-7) | Worker |
| Mautic Cron | [TalhaRamzan/railway-mautic-7](https://github.com/TalhaRamzan/railway-mautic-7) | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_PASSWORD` | MariaDB | (secret) |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) |
| `ADMIN_PASSWORD` | Mautic | (secret) |
| `MAUTIC_DB_PASSWORD` | Mautic | (secret) |
| `MAUTIC_DB_PASSWORD` | Mautic Worker | (secret) |
| `MAUTIC_DB_PASSWORD` | Mautic Cron | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "export MARIADB_DATABASE=${MARIADB_DATABASE:-mautic} MARIADB_USER=${MARIADB_USER:-mautic}; exec docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --skip-name-resolve"`
- **Volume:** `/var/lib/mysql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "export DOCKER_MAUTIC_ROLE=mautic_worker; exec /usr/local/bin/railway-entrypoint.sh"`
- **Start command:** `/bin/sh -c "export DOCKER_MAUTIC_ROLE=mautic_cron; exec /usr/local/bin/railway-entrypoint.sh"`

**Category:** Automation · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/mautic-7)
