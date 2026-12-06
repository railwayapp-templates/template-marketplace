# Deploy Neo4j Community Graph Database on Railway

Graph database with Browser over HTTPS, Bolt via TCP proxy, daily backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/neo4j-526-lts-community)

## About

Neo4j is a native graph database: data is stored as nodes and relationships and queried with Cypher. This community template runs Neo4j Community Graph Database Edition with the APOC library, Neo4j Browser on your HTTPS domain, Bolt for drivers through a Railway TCP proxy, a generated password, and a daily backup job that writes to a Railway Bucket.

Neo4j needs one long-running server with persistent storage, enough memory for its JVM heap and page cache, and two ways in: HTTP for Neo4j Browser and the HTTP API, and the Bolt protocol for application drivers. This template runs the official Neo4j image on a Railway volume and puts a small Caddy proxy in front of it, so Neo4j Browser on the HTTPS domain reaches Bolt over a secure WebSocket on the same domain. Drivers connect through a Railway TCP proxy, with TLS on Bolt using a self-signed certificate. Authentication is always on: the password of the `neo4j` user is generated at deploy. Memory is sized from the service's limit, and a cron job exports the graph every night with APOC while Neo4j keeps running.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | [baranberkay96/neo4j-railway](https://github.com/baranberkay96/neo4j-railway) (branch: main) (root: /services/neo4j) | TCP service |
| Neo4j Backup | [baranberkay96/neo4j-railway](https://github.com/baranberkay96/neo4j-railway) (branch: main) (root: /services/backup) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Neo4j | 8080 | Port of the HTTPS entry point (Caddy: Neo4j Browser, HTTP API and Bolt over WebSocket). |
| `DB_USER` | Neo4j | (secret) | Database user (Neo4j's built-in admin user; informational, referenced by the backup job). |
| `PLUGINS` | Neo4j | ["apoc"] | JSON list of Neo4j plugins (APOC is bundled; others such as graph-data-science are downloaded at boot). |
| `BOLT_TLS` | Neo4j | optional | TLS on Bolt with a self-signed certificate: disabled, optional (default) or required. |
| `DB_PASSWORD` | Neo4j | (secret) | Password of the neo4j user (min. 8 characters). Set on the first boot; later only with DB_PASSWORD_RESET=true. |
| `MEMORY_HEAP` | Neo4j | auto | JVM heap, e.g. 1g or 4g. auto = 30% of the memory limit, 256m-1g. |
| `MEMORY_PAGECACHE` | Neo4j | auto | Page cache for graph data, e.g. 1g or 8g. auto = 20% of the memory limit, 128m-1g. |
| `DB_PASSWORD_RESET` | Neo4j | (secret) | true = set the neo4j user's password to DB_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `BOLT_ADVERTISED_ADDRESS` | Neo4j | - | host:port drivers are told to use (the Railway TCP proxy to Bolt). |
| `DB_HOST` | Neo4j Backup | - | Neo4j private hostname. |
| `DB_NAME` | Neo4j Backup | neo4j | Database to back up and restore. |
| `DB_USER` | Neo4j Backup | (secret) | User for backups (kept in sync by reference). |
| `DB_PASSWORD` | Neo4j Backup | (secret) | Password of that user (kept in sync by reference). |
| `RESTORE_RUN` | Neo4j Backup | latest | Restore only (start command /usr/local/bin/neo4j-backup restore): run folder, or latest. Loads only into an empty database. |
| `DB_BOLT_PORT` | Neo4j Backup | 7687 | Neo4j Bolt port on the private network (restore). |
| `DB_HTTP_PORT` | Neo4j Backup | 7474 | Neo4j HTTP API port on the private network (export). |
| `BACKUP_PREFIX` | Neo4j Backup | neo4j | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `BACKUP_KEEP_MIN` | Neo4j Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_S3_BUCKET` | Neo4j Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | Neo4j Backup | - | Bucket region. |
| `BACKUP_ZSTD_LEVEL` | Neo4j Backup | 6 | zstd level 1 (fast) to 19 (small). |
| `BACKUP_S3_ENDPOINT` | Neo4j Backup | - | Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | Neo4j Backup | 300 | How long a run waits for Neo4j before failing. |
| `BACKUP_RETENTION_DAYS` | Neo4j Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | Neo4j Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | Neo4j Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | Neo4j Backup | (secret) | Bucket secret key. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7687
- **Volume:** `/data`

**Category:** Storage · **Tags:** neo4j, graph-database, cypher, apoc, knowledge-graph · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/neo4j-526-lts-community)
