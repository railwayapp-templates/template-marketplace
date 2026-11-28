# Deploy FreshRSS on Railway

Self-hosted RSS feed aggregator and reader

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freshrss-2)

## About

[FreshRSS](https://github.com/FreshRSS/FreshRSS) is a self-hosted RSS and Atom feed aggregator that is fast, light and configurable, with multi-user and API support.

This template runs the official `freshrss/freshrss:latest` image with SQLite and a persistent volume at `/var/www/FreshRSS/data`. The installation is done automatically on first start: the admin user is `admin` and the password (also used for the API) is the generated `ADMIN_PASSWORD` variable on the service. Feeds refresh every 15 minutes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FreshRSS | `freshrss/freshrss:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'export FRESHRSS_INSTALL="--default-user admin --language en --api-enabled --base-url https://$RAILWAY_PUBLIC_DOMAIN"; export FRESHRSS_USER="--user admin --password $ADMIN_PASSWORD --api-password $ADMIN_PASSWORD"; exec ./Docker/entrypoint.sh sh -c "([ -z \"$CRON_MIN\" ] || cron) && . /etc/apache2/envvars && exec apache2 -D FOREGROUND"'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/FreshRSS/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/freshrss-2)
