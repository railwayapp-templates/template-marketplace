# Deploy Budibase on Railway

Low-code platform for building internal tools, forms and workflows

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/budibase)

## About

[Budibase](https://github.com/Budibase/budibase) is an open-source low-code platform for building internal tools, admin panels and workflows on top of your data.

This template runs the official all-in-one `budibase/budibase:latest` image (it bundles CouchDB, MinIO and Redis) with a persistent volume at `/data`. The first start can take a few minutes. The admin account is created automatically: sign in with email `admin@example.com` and the random `BB_ADMIN_USER_PASSWORD` generated into the service variables (read it in the Variables tab), then change the email in the settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Budibase | `budibase/budibase:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BB_ADMIN_USER_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'cd /; export BB_ADMIN_USER_EMAIL=admin@example.com; exec ./runner.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/budibase)
