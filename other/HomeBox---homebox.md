# Deploy HomeBox on Railway

Self-hosted home inventory: items, locations, warranties and QR labels

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/homebox)

## About

HomeBox is an open-source home inventory app. It keeps track of your belongings: where each item is stored, its labels, purchase details, warranties, maintenance records, receipts and photos. You can print QR labels for boxes and shelves. It is a single Go service with an embedded SQLite database, so it runs on very little memory.

This template builds HomeBox 0.27.1 from the [aalfath/homebox-railway-template](https://github.com/aalfath/homebox-railway-template) repository, which pins the official image by digest. Railway gives it a public HTTPS domain and checks `/api/v1/status` before routing traffic. The SQLite database and every uploaded file live on one volume mounted at `/data`, so they survive redeploys. Railway generates the API key pepper HomeBox requires, and nothing has to be filled in at deploy time. Open the URL and register the first account. Because the service builds from the repository, Railway notifies you when a newer HomeBox version is merged, and you choose when to apply it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HomeBox | [aalfath/homebox-railway-template](https://github.com/aalfath/homebox-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7745 | Port HomeBox listens on; Railway's domain and health check use it. |
| `HBOX_AUTH_API_KEY_PEPPER` | (secret) | Generated 64-character secret HomeBox needs to hash API keys; changing it invalidates existing API keys. |
| `HBOX_OPTIONS_ALLOW_REGISTRATION` | true | Lets the first user sign up; set to false after your accounts exist. |

## Configuration

- **Healthcheck:** `/api/v1/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/homebox)
