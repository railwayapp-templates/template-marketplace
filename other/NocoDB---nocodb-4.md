# Deploy NocoDB on Railway

Open-source Airtable alternative: turn any database into a spreadsheet

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nocodb-4)

## About

[NocoDB](https://github.com/nocodb/nocodb) is an open-source no-code database platform: it gives a spreadsheet-style interface, forms, views and APIs on top of a database.

This template runs the official `nocodb/nocodb:latest` image with a persistent volume at `/usr/app/data`. NocoDB stores its own metadata in a built-in SQLite database there, so bases and settings survive redeploys. A random `NC_AUTH_JWT_SECRET` is generated for you. On first visit, sign up with an email and password; the first user becomes the super admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NocoDB | `nocodb/nocodb:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `NC_AUTH_JWT_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/nocodb-4)
