# Deploy MongoDB 8 Replica Set (Prisma-Ready) with Backups on Railway

Single-node replica set for transactions and change streams, with backups.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mongodb-8-replica-set-prisma-ready-with-)

## About

MongoDB 8.0 Community Server as a single-node replica set, ready for Prisma, multi-document transactions and change streams. Root user, keyFile and replica set are set up automatically on the first boot, and a daily job stores consistent dumps in a Railway Bucket with retention. Community template, not affiliated with MongoDB, Inc.

A standalone `mongod` rejects transactions and change streams, so Prisma's MongoDB connector, Mongoose sessions and `watch()` fail on it. This template runs the official `mongo:8.0.34` image as replica set `rs0` with one member. On the first boot it creates the root user, writes the keyFile from a generated secret and initiates the set with the service's private hostname. It keeps that hostname in sync, sizes the WiredTiger cache from the container's memory limit and listens on IPv4 and IPv6. Connection variables use the same names as Railway's MongoDB, and a cron job backs everything up to a Bucket.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | [baranberkay96/mongodb-railway](https://github.com/baranberkay96/mongodb-railway) (branch: main) (root: /services/mongodb) | Database |
| MongoDB Backup | [baranberkay96/mongodb-railway](https://github.com/baranberkay96/mongodb-railway) (branch: main) (root: /services/backup) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGOHOST` | MongoDB | - | Private hostname of this database (mongodb.railway.internal), same as Railway's MongoDB. |
| `MONGOPORT` | MongoDB | 27017 | MongoDB port (fixed: mongod always listens on 27017). |
| `MONGOUSER` | MongoDB | - | Root user name for clients and the Data panel. |
| `MONGO_URL` | MongoDB | - | Private connection string (replica set, private network only). Other services reference it as MongoDB.MONGO_URL. |
| `DATABASE_URL` | MongoDB | - | Prisma-style URL with the database name (private network). Set your app's DATABASE_URL to a reference of it. |
| `MONGOPASSWORD` | MongoDB | (secret) | Root password for clients and the Data panel. |
| `MONGO_DATABASE` | MongoDB | railway | Application database used in DATABASE_URL (MongoDB creates it on the first write). |
| `MONGO_PUBLIC_URL` | MongoDB | - | Connection from outside Railway through the TCP proxy (directConnection=true; no TLS; egress is billed). |
| `MONGOD_EXTRA_ARGS` | MongoDB | - | Extra mongod flags, space-separated (e.g. --setParameter notablescan=1). Do not repeat flags the wrapper sets. |
| `MONGO_FTDC_ENABLED` | MongoDB | false | Full-time diagnostic data capture into the volume (false, as in Railway's MongoDB). true when MongoDB support asks for it. |
| `MONGO_SELF_RESOLVE` | MongoDB | hosts | hosts = map the member host to 127.0.0.1 inside this container so mongod finds itself at boot; dns = wait for Railway DNS. |
| `DATABASE_PUBLIC_URL` | MongoDB | - | Prisma-style URL through the TCP proxy, e.g. for prisma db push from your machine. |
| `MONGO_CACHE_SIZE_GB` | MongoDB | auto | WiredTiger cache. auto = 50% of (memory budget - 1 GB), at least 0.25; or a number of GB (0.25-1024). |
| `MONGO_OPLOG_SIZE_MB` | MongoDB | auto | Oplog size. auto = 5% of the volume (128-2048 MB) when first created; a number >= 990 also resizes an existing oplog. |
| `MONGO_MEMORY_LIMIT_MB` | MongoDB | auto | RAM the cache is planned for. auto = the container limit capped at 8192 MB; or a number of MB. |
| `MONGO_REPLICA_SET_KEY` | MongoDB | - | keyFile content for internal replica-set authentication, written to a 0400 file at every boot. Not a client password. |
| `MONGO_RSEQ_WORKAROUND` | MongoDB | auto | auto = disable TCMalloc per-CPU caches on Linux 6.19.0-7.0.13, where mongod 8.0.34 refuses to start (SERVER-121912); on/off. |
| `MONGO_REPLICA_SET_HOST` | MongoDB | - | Member host stored in the replica-set config; drivers connect to it. Kept in sync at boot if the private hostname changes. |
| `MONGO_REPLICA_SET_NAME` | MongoDB | rs0 | Replica set name (replicaSet= in connection strings). Fixed after the first boot. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Root password, generated at deploy (letters only, URL-safe). Set on the first boot only: change it with db.changeUserPassword() first, then here. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root user created on the first boot (role root on admin). Changing it later does not rename the user. |
| `MONGO_URL` | MongoDB Backup | - | Private replica-set URL of the database (root user; needed for --oplog and full dumps). |
| `BACKUP_OPLOG` | MongoDB Backup | true | true = mongodump --oplog (point-in-time consistent dump). false if --db/--query filters are added below. |
| `BACKUP_PREFIX` | MongoDB Backup | mongodb | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/mongodb.archive.gz and MANIFEST.txt. |
| `BACKUP_VERIFY` | MongoDB Backup | full | full = re-read the whole archive (gzip check) and its header; quick = header only (mongorestore --dryRun). |
| `BACKUP_ATTEMPTS` | MongoDB Backup | 2 | mongodump attempts per run (--oplog fails if a collection is renamed during the dump). |
| `BACKUP_KEEP_MIN` | MongoDB Backup | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_S3_BUCKET` | MongoDB Backup | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | MongoDB Backup | - | Bucket region. |
| `BACKUP_RESTORE_RUN` | MongoDB Backup | - | One-shot restore: a run folder (e.g. 20261031T031500Z) restored into MONGO_URL on the next run. Clear it afterwards. |
| `BACKUP_S3_ENDPOINT` | MongoDB Backup | - | Bucket S3 endpoint. |
| `BACKUP_WAIT_SECONDS` | MongoDB Backup | 300 | How long a run waits for a writable primary before failing. |
| `BACKUP_RESTORE_USERS` | MongoDB Backup | false | true = a restore also replaces users and roles (the root password then becomes the archived one). |
| `BACKUP_RETENTION_DAYS` | MongoDB Backup | 14 | Delete complete runs older than this many days. |
| `BACKUP_S3_ACCESS_KEY_ID` | MongoDB Backup | - | Bucket access key. |
| `BACKUP_S3_FORCE_PATH_STYLE` | MongoDB Backup | false | Keep false: Railway Buckets use virtual-hosted-style URLs. true only for buckets whose Credentials tab says path-style. |
| `BACKUP_MONGODUMP_EXTRA_ARGS` | MongoDB Backup | - | Extra mongodump flags, space-separated (e.g. --nsExclude=analytics.events). |
| `BACKUP_S3_SECRET_ACCESS_KEY` | MongoDB Backup | (secret) | Bucket secret key. |

## Configuration

- **TCP Proxies:** 27017
- **Volume:** `/data/db`

**Category:** Storage · **Tags:** mongodb, mongo, replica-set, prisma, transactions · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/mongodb-8-replica-set-prisma-ready-with-)
