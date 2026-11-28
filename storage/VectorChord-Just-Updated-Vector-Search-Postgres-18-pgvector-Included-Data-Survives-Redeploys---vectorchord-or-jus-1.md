# Deploy VectorChord | (Just Updated) Vector Search Postgres 18, pgvector Included, Data Survives Redeploys on Railway

VectorChord + pgvector on PostgreSQL 18, extensions on, generated password

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vectorchord-or-jus-1)

## About

**Built for an LLM agent to deploy and use.** There is no setup step and nothing to fill in: a 32-character password is generated at deploy time, a database named `railway` is created, and the `vchord` and `vector` extensions are already enabled in it. The contract below lists every URL, variable name and the one script that proves it works.

VectorChord is a PostgreSQL extension for vector similarity search from TensorChord, the successor to pgvecto.rs. It adds the `vchordrq` index, an IVF index with RaBitQ quantization, on top of pgvector's `vector` type, so embeddings from an LLM or an embedding model are searched with plain SQL. It is used for RAG, semantic search, recommendations and agent memory on a database you already know how to run.

This template runs one service, `vectorchord`, built from the official `tensorchord/vchord-postgres` image (VectorChord 1.1.1 with pgvector 0.8.2 on PostgreSQL 18, pinned by digest). The start command preloads `vchord` and `vector`, creates both extensions in the `railway` database on first boot, and then hands over to the stock Postgres entrypoint. The data volume is mounted at `/var/lib/postgresql` and PGDATA stays at its default subdirectory, so the `lost+found` folder Railway puts at the volume root never lands inside the data directory. The start command runs as root so the root-owned volume is writable, and prints the user id and mount owner in the deploy log. `shared_buffers`, `effective_cache_size`, `work_mem` and the worker counts are computed from the container limits, not from the host's RAM. The database port is exposed on a Railway TCP proxy; services in the same project use the private address.

VectorChord is dual licensed under AGPLv3 and Elastic License v2. This template deploys the unmodified upstream image for the deployer's own use.

### Agent contract

- Public URL: none over HTTP. The database is reached on the TCP proxy as `DATABASE_URL` (host `RAILWAY_TCP_PROXY_DOMAIN`, port `RAILWAY_TCP_PROXY_PORT`).
- Private URL: `postgresql://postgres:POSTGRES_PASSWORD@vectorchord.railway.internal:5432/railway`, exposed as `DATABASE_PRIVATE_URL`.
- Credentials: user `postgres`, password in `POSTGRES_PASSWORD`, database `railway`.
- Auth: PostgreSQL password authentication (SCRAM-SHA-256) in the connection string. A wrong password is refused. The server does not offer TLS, so use the private URL for anything sensitive.
- Health: no HTTP health path (a TCP proxy and an HTTP healthcheck cannot share a service). Readiness is `pg_isready -d "$DATABASE_URL"` returning `accepting connections`, or a successful `psql "$DATABASE_URL" -c 'select 1'`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vectorchord | `tensorchord/vchord-postgres:pg18-v1.1.1@sha256:700ff05ebdc7e4afd4dd8442e0684293046c3833677fec326550000a04cf8a91` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'eval "$(echo IyBWZWN0b3JDaG9yZCBib290OiBzaXplIFBvc3RncmVzIGZyb20gdGhlIGNvbnRhaW5lciBsaW1pdHMsIGVuYWJsZSB0aGUgZXh0ZW5zaW9ucyBvbiBmaXJzdCBpbml0LCBoYW5kIG92ZXIgdG8gdGhlIHN0b2NrIGVudHJ5cG9pbnQuCnVuc2V0IFBHSE9TVCBQR1BPUlQgUEdVU0VSIFBHUEFTU1dPUkQgUEdEQVRBQkFTRQpNPSQoY2F0IC9zeXMvZnMvY2dyb3VwL21lbW9yeS5tYXggMj4vZGV2L251bGwpOyBNPSR7TTotbWF4fQpbICIkTSIgPSBtYXggXSAmJiBNPTIxNDc0ODM2NDgKTUI9JCgoTS8xMDQ4NTc2KSkKU0I9JCgoTUIvNCkpOyBbICIkU0IiIC1sdCAxMjggXSAmJiBTQj0xMjgKRUM9JCgoTUIqMy81KSk7IFsgIiRFQyIgLWx0IDI1NiBdICYmIEVDPTI1NgpNVz0kKChNQi81KSk7IFsgIiRNVyIgLWx0IDY0IF0gJiYgTVc9NjQ7IFsgIiRNVyIgLWd0IDIwNDggXSAmJiBNVz0yMDQ4CldNPSQoKE1CLzY0KSk7IFsgIiRXTSIgLWx0IDQgXSAmJiBXTT00OyBbICIkV00iIC1ndCA2NCBdICYmIFdNPTY0CnNldCAtLSAkKGNhdCAvc3lzL2ZzL2Nncm91cC9jcHUubWF4IDI+L2Rldi9udWxsKTsgUT0kezE6LW1heH07IFA9JHsyOi0xMDAwMDB9CmlmIFsgIiRRIiA9IG1heCBdOyB0aGVuIEM9MjsgZWxzZSBDPSQoKFEvUCkpOyBmaQpbICIkQyIgLWx0IDEgXSAmJiBDPTEKUE09JCgoQy8yKSk7IFsgIiRQTSIgLWx0IDEgXSAmJiBQTT0xOyBbICIkUE0iIC1ndCA0IF0gJiYgUE09NApleHBvcnQgUE9TVEdSRVNfVVNFUj1wb3N0Z3JlcyBQT1NUR1JFU19EQj1yYWlsd2F5Cm1rZGlyIC1wIC9kb2NrZXItZW50cnlwb2ludC1pbml0ZGIuZApwcmludGYgJ0NSRUFURSBFWFRFTlNJT04gSUYgTk9UIEVYSVNUUyB2ZWN0b3I7XG5DUkVBVEUgRVhURU5TSU9OIElGIE5PVCBFWElTVFMgdmNob3JkIENBU0NBREU7XG4nID4gL2RvY2tlci1lbnRyeXBvaW50LWluaXRkYi5kLzEwLXZlY3RvcmNob3JkLnNxbAplY2hvICJbcmFpbHdheV0gdWlkPSQoaWQgLXUpIG93bmVyPSQoc3RhdCAtYyAldTolZyAvdmFyL2xpYi9wb3N0Z3Jlc3FsKSBtZW09JHtNQn1NQiBjcHU9JEMgc2hhcmVkX2J1ZmZlcnM9JHtTQn1NQiBlZmZlY3RpdmVfY2FjaGVfc2l6ZT0ke0VDfU1CIG1haW50ZW5hbmNlX3dvcmtfbWVtPSR7TVd9TUIgd29ya19tZW09JHtXTX1NQiBkc209bW1hcCIKZXhlYyBkb2NrZXItZW50cnlwb2ludC5zaCBwb3N0Z3JlcyBcCiAgLWMgc2hhcmVkX3ByZWxvYWRfbGlicmFyaWVzPXZjaG9yZCx2ZWN0b3IgXAogIC1jIGR5bmFtaWNfc2hhcmVkX21lbW9yeV90eXBlPW1tYXAgXAogIC1jIHNoYXJlZF9idWZmZXJzPSR7U0J9TUIgLWMgZWZmZWN0aXZlX2NhY2hlX3NpemU9JHtFQ31NQiBcCiAgLWMgbWFpbnRlbmFuY2Vfd29ya19tZW09JHtNV31NQiAtYyB3b3JrX21lbT0ke1dNfU1CIFwKICAtYyBtYXhfd29ya2VyX3Byb2Nlc3Nlcz0kKChDKzgpKSAtYyBtYXhfcGFyYWxsZWxfd29ya2Vycz0kQyBcCiAgLWMgbWF4X3BhcmFsbGVsX3dvcmtlcnNfcGVyX2dhdGhlcj0kUE0gLWMgbWF4X3BhcmFsbGVsX21haW50ZW5hbmNlX3dvcmtlcnM9JFBNCg== | base64 -d)"'`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/vectorchord-or-jus-1)
