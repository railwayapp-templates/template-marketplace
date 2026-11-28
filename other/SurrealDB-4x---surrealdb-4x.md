# Deploy SurrealDB 4.x on Railway

A scalable, distributed, collaborative, document-graph database

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/surrealdb-4x)

## About

This template runs one SurrealDB 4.x node from the official `surrealdb/surrealdb:v4` image. Data is stored with SurrealKV on a Railway volume at `/data`, backed up daily. A root user and password are generated when you deploy, guest access is denied, and the database is reachable over HTTPS and WebSockets on a public domain and over Railway's private network.

SurrealDB 4.x is a single binary that serves its HTTP and WebSocket APIs on one port (8000 here). On a single node it stores data with SurrealKV, which is now its only on-disk engine: RocksDB was removed in 4.0. Clusters run on TiKV through a separate `surreal-tikv` build, which this template doesn't use. Hosting it yourself comes down to a persistent disk for the datastore, TLS in front of the API, and a private route for your app to reach it. On Railway the volume, the TLS-terminated public domain and the private network all come with the template.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SurrealDB 4.x (Latest) | `surrealdb/surrealdb:v4` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | - | The internal port railway will route external traffic to |
| `SURREAL_LOG` | trace | The logging level for the database server |
| `SURREAL_URL` | - | Public database URL |
| `SURREAL_BIND` | - | The hostname or ip address to listen for connections on |
| `SURREAL_HOST` | - | Public database hostname |
| `SURREAL_PASS` | - | The password for the initial database user |
| `SURREAL_PATH` | - | Database path used for storing data |
| `SURREAL_PORT` | 443 | Public database port |
| `SURREAL_USER` | (secret) | The username for the initial database user |
| `SURREAL_HTTP_URL` | - | Public database HTTP URL |
| `SURREAL_PRIVATE_URL` | - | Private database URL |
| `SURREAL_PRIVATE_HOST` | - | Private database hostname |
| `SURREAL_PRIVATE_PORT` | 8000 | The Private port that Surreal runs on |
| `SURREAL_CAPS_ALLOW_ALL` | true | Allow all capabilities |
| `SURREAL_HTTP_PRIVATE_URL` | - | Private database HTTP URL |

## Configuration

- **Start command:** `/surreal start --deny-guests`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/surrealdb-4x)
