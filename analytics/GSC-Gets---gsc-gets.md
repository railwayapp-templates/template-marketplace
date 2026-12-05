# Deploy GSC Gets on Railway

Self-hosted Google Search Console dashboard with unlimited history

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gsc-gets)

## About

GSC Gets is a self-hosted Google Search Console dashboard for your own sites. It syncs every property into its own database daily, so you keep history past Google's 16-month limit and get past the 1,000-row cap. It adds rank and SERP tracking, site-health checks and client reports.

GSC Gets runs as one service, built from its Dockerfile, with a SQLite database on a Railway volume mounted at `/data`. This template creates the service, the volume and a public domain. You enter your email; a 20-character owner password is generated and shown in the service's Variables tab as `OWNER_PASSWORD`. On first boot the container generates a session secret, sets the public URL from the Railway domain and creates your owner account. To pull Search Console data, add a Google OAuth client (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`) and connect your Google account in Settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gsc-gets | [lemur001/gsc-gets](https://github.com/lemur001/gsc-gets) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OWNER_EMAIL` | - | Your email address. This is your login for GSC Gets. |
| `OWNER_PASSWORD` | (secret) | Your login password, generated for you. Find it in this service's Variables tab after deploy; change it in Settings. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** HTML, TypeScript, JavaScript, CSS, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/gsc-gets)
