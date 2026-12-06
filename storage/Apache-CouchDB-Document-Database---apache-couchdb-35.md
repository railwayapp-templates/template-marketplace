# Deploy Apache CouchDB Document Database on Railway

Single-node CouchDB with Fauxton, Obsidian LiveSync CORS and backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-couchdb-35)

## About

Apache CouchDB is a document database that speaks HTTP and JSON and replicates between servers, browsers (PouchDB) and phones. This community template runs CouchDB 3.5 as a ready-to-use single node with the Fauxton admin UI, a login required for every request, CORS set up for Obsidian's Self-hosted LiveSync plugin, and daily backups of every database to a Railway Bucket.

A fresh CouchDB container is not usable yet: the system databases must be created, an admin must exist, and on a public URL anonymous requests should be refused. Sync clients such as Obsidian LiveSync also need CORS, large request sizes and a stable server UUID so replication checkpoints survive restarts. This template configures single-node mode, creates the admin from generated variables, requires a login everywhere except the `/_up` healthcheck, keeps the server UUID in the volume, listens on IPv4 and IPv6, and backs up all databases nightly with couchbackup, compressed and verified, with retention and a restore command.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CouchDB Backup | [baranberkay96/couchdb-railway](https://github.com/baranberkay96/couchdb-railway) (branch: main) (root: /services/backup) | Worker |
| CouchDB | [baranberkay96/couchdb-railway](https://github.com/baranberkay96/couchdb-railway) (branch: main) (root: /services/couchdb) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `RESTORE_RUN` | CouchDB Backup | latest | Restore only (start command /usr/local/bin/couchdb-backup restore): run folder, or latest. |
| `COUCHDB_HOST` | CouchDB Backup | - | CouchDB private hostname. |
| `COUCHDB_PORT` | CouchDB Backup | - | CouchDB port. |
| `COUCHDB_USER` | CouchDB Backup | (secret) | Admin account used for backups (kept in sync by reference). |
| `BACKUP_PREFIX` | CouchDB Backup | couchdb | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/. |
| `RESTORE_TARGET` | CouchDB Backup | - | Restore only: NEW database to restore into. Empty = {database}_restored; existing databases are never touched. |
| `BACKUP_KEEP_MIN` | CouchDB Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_DATABASES` | CouchDB Backup | - | Databases to back up, comma-separated. Empty = every database (plus _users). |
| `BACKUP_S3_BUCKET` | CouchDB Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | CouchDB Backup | - | Bucket region. |
| `COUCHDB_PASSWORD` | CouchDB Backup | (secret) | Password of that account. |
| `RESTORE_DATABASE` | CouchDB Backup | - | Restore only: database to restore. |
| `BACKUP_ZSTD_LEVEL` | CouchDB Backup | 6 | zstd level 1 (fast) to 19 (small). |
| `BACKUP_ATTACHMENTS` | CouchDB Backup | false | true = include attachments (couchbackup marks this experimental; LiveSync does not use attachments). |
| `BACKUP_S3_ENDPOINT` | CouchDB Backup | - | Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | CouchDB Backup | 300 | How long a run waits for CouchDB before failing. |
| `BACKUP_INCLUDE_USERS` | CouchDB Backup | true | Also back up the _users database (CouchDB user accounts with password hashes). |
| `BACKUP_RETENTION_DAYS` | CouchDB Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | CouchDB Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | CouchDB Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. |
| `BACKUP_S3_SECRET_ACCESS_KEY` | CouchDB Backup | (secret) | Bucket secret key. |
| `PORT` | CouchDB | 5984 | CouchDB HTTP port: public HTTPS domain, healthcheck (/_up) and Fauxton (/_utils). |
| `NODENAME` | CouchDB | 127.0.0.1 | Erlang node name suffix (couchdb@127.0.0.1). Do not change after the first boot: shard maps use it. |
| `COUCHDB_URL` | CouchDB | - | Admin URL over the private network for other services (PouchDB, nano, replication). |
| `COUCHDB_USER` | CouchDB | (secret) | Server admin created at boot (Fauxton login, LiveSync username). |
| `COUCHDB_SECRET` | CouchDB | (secret) | Secret that signs session cookies. Keep it stable or every session ends. |
| `COUCHDB_PASSWORD` | CouchDB | (secret) | Server admin password, generated at deploy and re-applied at every boot. Under 12 characters locks the admin (see the deploy log). |
| `COUCHDB_PUBLIC_URL` | CouchDB | - | Public HTTPS URL (LiveSync URI, Fauxton at /_utils, replication from devices). |
| `COUCHDB_CORS_ORIGINS` | CouchDB | app://obsidian.md,capacitor://localhost,http://localhost | Origins allowed by CORS with credentials, comma-separated. The default lets Obsidian desktop and mobile (Self-hosted LiveSync) connect; empty = CORS off. |
| `COUCHDB_ERLANG_COOKIE` | CouchDB | - | Erlang distribution cookie (single node; needed only if you later cluster). |
| `COUCHDB_MAX_DOCUMENT_SIZE` | CouchDB | 50000000 | Largest document in bytes (LiveSync recommends 50 MB). |
| `COUCHDB_REQUIRE_VALID_USER` | CouchDB | (secret) | true = every request except GET /_up needs a login (recommended on a public domain). |
| `COUCHDB_MAX_HTTP_REQUEST_SIZE` | CouchDB | 4294967296 | Largest HTTP request in bytes (bulk uploads, replication). |

## Configuration

- **Healthcheck:** `/_up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/couchdb/data`

**Category:** Storage · **Tags:** couchdb, nosql, document-database, sync, obsidian · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/apache-couchdb-35)
