# Deploy CommaFeed on Railway

Self-hosted RSS reader with Fever and Google Reader APIs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/commafeed)

## About

CommaFeed is a Google Reader-inspired self-hosted RSS reader: subscribe to feeds, organize them into categories, and read everything in one fast web UI — with Fever and Google Reader APIs for mobile apps. One click deploys the official image (Athou/commafeed 7.4.1, Apache-2.0) as a single service with an embedded H2 database. The deploy form has two generated fields — an admin password and a session encryption key — and nothing else to fill in. On first boot the admin account (`admin` + your generated password) is created automatically; log in and subscribe to your first feed.

CommaFeed runs as one Quarkus native-binary service from the official image, pinned by digest. The embedded H2 database, search index, and uploads live on a Railway volume (`/commafeed/data`) and survive redeploys. The native binary boots in about a second and runs comfortably in 256 MB, so it fits easily on the Hobby plan with no companion services. Railway's injected `PORT` is mapped to the app port on every boot, and the healthcheck is upstream's own `/openapi` endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| commafeed | [INAPP-Mobile/commafeed](https://github.com/INAPP-Mobile/commafeed) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `COMMAFEED_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/openapi`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/commafeed/data`

**Category:** CMS · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/commafeed)
