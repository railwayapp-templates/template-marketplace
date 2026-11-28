# Deploy rqlite on Railway

Lightweight distributed relational database built on SQLite

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rqlite-1)

## About

[rqlite](https://github.com/rqlite/rqlite) is a lightweight, distributed relational database that uses SQLite as its storage engine and is operated through a simple HTTP API.

This template runs the official `rqlite/rqlite:10.6.5` image as a single node on port 4001 with a persistent volume at `/rqlite/file`. A start command writes an authentication file from the service variables `RQLITE_USER` and `RQLITE_PASSWORD`, which are generated at deploy time; every API request needs those credentials as HTTP Basic auth (only the `/readyz` health check is anonymous). Open the Variables tab to read them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rqlite | `rqlite/rqlite:10.6.5` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `RQLITE_USER` | (secret) |
| `RQLITE_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'printf "[{\"username\":\"%s\",\"password\":\"%s\",\"perms\":[\"all\"]},{\"username\":\"*\",\"perms\":[\"ready\"]}]" "$RQLITE_USER" "$RQLITE_PASSWORD" > /tmp/auth.json && exec rqlited -auth /tmp/auth.json -node-id 1 -http-addr 0.0.0.0:4001 -http-adv-addr 127.0.0.1:4001 -raft-addr 0.0.0.0:4002 -raft-adv-addr 127.0.0.1:4002 /rqlite/file/data'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rqlite/file`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/rqlite-1)
