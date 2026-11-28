# Deploy Datasette on Railway

Explore and publish SQLite databases with a web UI and JSON API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/datasette-1)

## About

[Datasette](https://github.com/simonw/datasette) is a tool for exploring and publishing data. It turns SQLite databases into a browsable website with filters, SQL queries and a JSON API.

This template runs the official `datasetteproject/datasette` image and serves `/data/data.db` on port 8080 with a persistent volume at `/data`. The database file is created empty on first start, so the site comes up immediately. Datasette is read-only: put your own SQLite file at `/data/data.db` in the volume (for example by copying it in with the Railway CLI) and redeploy to publish it.

There is no login. Everything in the database is public, so only publish data you want to share.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Datasette | `datasetteproject/datasette:latest` | Web service |

## Configuration

- **Start command:** `datasette serve --create -h 0.0.0.0 -p 8080 /data/data.db`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/datasette-1)
