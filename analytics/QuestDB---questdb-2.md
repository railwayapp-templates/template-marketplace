# Deploy QuestDB on Railway

Fast time-series database with SQL, a web console and a REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/questdb-2)

## About

[QuestDB](https://github.com/questdb/questdb) is an open-source time-series database with fast ingestion, SQL queries and a built-in web console.

This template runs the official `questdb/questdb:10.1.0` image with a persistent volume at `/var/lib/questdb`. The web console and REST API are served on port 9000 and are protected by HTTP Basic authentication: the username and password are generated at deploy time and stored in the service variables `QDB_HTTP_USER` and `QDB_HTTP_PASSWORD`. Open the Variables tab to read them, then sign in at the public URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| QuestDB | `questdb/questdb:10.1.0` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `QDB_HTTP_USER` | (secret) |
| `QDB_HTTP_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/questdb`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/questdb-2)
