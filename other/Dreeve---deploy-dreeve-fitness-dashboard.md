# Deploy Dreeve on Railway

Private dashboard for your .fit, .gpx and Strava activity data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-dreeve-fitness-dashboard)

## About

This template deploys Dreeve, a self-hosted dashboard for sports and fitness activity files, as independent community packaging of dreeveapp/dreeve v5.9.1 (AGPL-3.0). It is not affiliated with or endorsed by Dreeve or Strava. The template runs in file-import mode with no Strava key.

Dreeve is open-source software under the AGPL-3.0 license, and this template runs it so your activity data stays in a database and file set you control.

Railway handles the container runtime, HTTPS domain, and restarts, while you keep ownership of the data on that volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dreeve | `ghcr.io/onepush-dev/dreeve:v5.9.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_URL` | - | Public HTTPS address of Dreeve; follows the Railway domain (must be the root of a domain) |
| `APP_SECRET` | (secret) | Generated secret that signs the admin session cookie; keep it stable (changing it logs the admin out) |
| `ADMIN_PASSWORD` | (secret) | Generated admin password; hashed with bcrypt at boot into ADMIN_PASSWORD_HASH. Sign in at /admin as admin |

## Configuration

- **Healthcheck:** `/admin/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-dreeve-fitness-dashboard)
