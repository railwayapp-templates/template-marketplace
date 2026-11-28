# Deploy Grist on Railway

Self-hosted Grist: relational spreadsheets, Python formulas, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grist-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/grist-2?utm_campaign=grist)

![Grist spreadsheet with linked tables](https://raw.githubusercontent.com/INAPP-Mobile/grist/main/assets/grist-screenshot.png)

Grist is a self-hosted relational spreadsheet — an Airtable alternative that pairs a familiar grid with the structure of a real database. Deploy it on Railway in one click: documents live as portable SQLite files on a persistent volume, formulas run in Python, and the REST API works out of the box.

Grist runs as a single service on Railway.

- **What gets deployed:** one Grist service (Node 22 + Python formula sandbox) on the pinned `gristlabs/grist` 1.7.22 image.
- **Database:** embedded SQLite — documents in `/persist/docs`, users and settings in `/persist/home.sqlite3`. No companion database service needed.
- **Persistence:** one Railway volume at `/persist`, so documents, users and settings survive redeploys.
- **First run:** paste the generated boot key at `/boot` and complete Quick setup (admin email, sign-in method, permission preset). The boot key is on the deploy form — no log-diving required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| grist | [INAPP-Mobile/grist](https://github.com/INAPP-Mobile/grist) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GRIST_SESSION_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/boot`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/persist`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/grist-2)
