# Deploy RushDB on Railway

Self-hosted RushDB 3: graph-native database for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rushdb)

## About

[RushDB](https://github.com/rush-db/rushdb) is a self-describing, graph-native database for AI agents. Write nested JSON and every object becomes a linked record; query it through its native HTTP protocol, SQL (also over the PostgreSQL wire protocol), Gremlin or Mongo-style filters. This template runs the self-hosted RushDB 3 engine, a single Rust binary with its own embedded storage.

This template runs:
- **RushDB** service from the official image `rushdb/rushdb:3`, HTTP API on port 3000 behind Railway's HTTPS domain
- **Volume** at `/data` holding the database files and the generated `config.yml`
- **Generated secret** `RUSHDB_TOKEN`, a 64-character token required on every data request (`Authorization: Bearer` header)
- **Auth**: `/health` and `/ready` are open; `/protocol/v1/execute` and `/metrics` reject requests without the token (401)
**After deploy:**
1. Open the RushDB service, go to Variables and copy `RUSHDB_TOKEN`.
2. Check the node: `curl https://YOUR-RAILWAY-DOMAIN/ready`
3. Write data: `curl https://YOUR-RAILWAY-DOMAIN/protocol/v1/execute -H "Authorization: Bearer YOUR-TOKEN" -H "Content-Type: application/json" -d '{"protocolVersion":1,"operation":{"kind":"ingest","ingest":{"kind":"documents","label":"COMPANY","documents":{"name":"Acme"}}}}'`
4. Point the JavaScript or Python SDK, the MCP server or LangChain integration at it in direct mode with `engineUrl` set to `https://YOUR-RAILWAY-DOMAIN` and the token.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RushDB | `rushdb/rushdb:3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | HTTP port the server listens on; the public domain targets it. |
| `RUSHDB_TOKEN` | (secret) | Boot token: full-access bearer token for the HTTP API and the PostgreSQL wire password. Generated at deploy. |
| `RUSHDB_LISTEN` | 0.0.0.0 | Bind address. Keep 0.0.0.0: an IPv6 value such as :: breaks restarts in RushDB 3.0.x (unquoted in the generated /data/config.yml). |
| `RUSHDB_DATA_DIR` | /data | Persistent data directory on the attached volume. |
| `RUSHDB_ALLOW_INSECURE_LISTEN` | true | Allows plain HTTP inside the container; Railway terminates TLS at its edge. |

## Configuration

- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/rushdb)
