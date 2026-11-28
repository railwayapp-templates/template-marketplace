# Deploy Shoutrrr on Railway

Write once, schedule posts to X, Bluesky, Mastodon and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-shoutrrr-social-scheduler)

## About

Shoutrrr is the social media scheduler from the team behind Coolify, not the containrrr/shoutrrr notification library.

Shoutrrr is the social media scheduler from the team behind Coolify, published upstream as coollabsio/shoutrrr under Apache-2.0.

It runs the unmodified upstream image as one service, with the web app, queue worker and scheduler in a single container.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| shoutrrr | `ghcr.io/onepush-dev/shoutrrr:1.5.9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_KEY` | - | Generated Laravel encryption key for sessions, cookies and stored social tokens; don't change it after first boot |
| `APP_URL` | - | Public HTTPS URL of the app, from the service's Railway domain; used for links and OAuth callbacks |
| `SHOUTRRR_ADMIN_PASSWORD` | (secret) | Generated password for the owner account admin@example.com, created on first boot |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/deploy-shoutrrr-social-scheduler)
