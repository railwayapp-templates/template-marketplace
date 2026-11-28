# Deploy wallabag-railway-template on Railway

Self-hosted read-it-later (Pocket alternative) - SQLite, zero prompts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wallabag-railway-template)

## About

Deploying provisions one service named wallabag, built from this repo's wrapper Dockerfile (official wallabag/wallabag image pinned by digest), and one Railway volume mounted at /var/www/wallabag/data that holds the SQLite database and the seeded credentials file. Three environment variables configure themselves: SYMFONY__ENV__DOMAIN_NAME derives from the auto-provisioned Railway public domain so RSS feeds and exports use correct absolute URLs, SYMFONY__ENV__SECRET gets a unique per-deploy value, and ADMIN_PASSWORD gets a generated value the first-boot wrapper applies to the admin account.

The first boot takes one to three minutes (the container runs the SQLite install and migrations before the web server starts); once the public endpoint answers, the app is ready. Then: read the generated password with railway ssh (or the dashboard SSH terminal) — cat /var/www/wallabag/data/default-creds.txt — log in as user wallabag, change the password in profile settings, and delete the credentials file. Registration is disabled by default, so the instance is single-user until you create more users.

Hosting wallabag yourself means your reading list, highlights, and archives stay in a database you own — no service can shut down, purge, or monetize them. This template keeps the operational footprint minimal: one service running the official image (nginx + php-fpm inside, listening on port 80), one volume for all state, and three self-resolving variables. There is no separate database service to back up, connect, or pay for; the SQLite file on the volume is the entire datastore, and the repo documents the upgrade path (bump the pinned digest, apply doctrine migrations via SSH).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wallabag | [lNamelessl/wallabag-railway-template](https://github.com/lNamelessl/wallabag-railway-template) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |
| `SYMFONY__ENV__SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/wallabag/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/wallabag-railway-template)
