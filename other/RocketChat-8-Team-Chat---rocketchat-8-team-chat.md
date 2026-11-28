# Deploy Rocket.Chat 8 Team Chat on Railway

Slack-style team chat with MongoDB replica set, S3 uploads and backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rocketchat-8-team-chat)

## About

Rocket.Chat is an open-source team chat platform: channels, direct messages, threads, file sharing, video calls and integrations, on a server you control. This community template runs Rocket.Chat 8.9.1 (Community edition) with a MongoDB 8.0 replica set, NATS for scaling, file uploads stored in a Railway Bucket, and daily database backups.

Rocket.Chat is a Node.js application that needs MongoDB running as a replica set: it relies on change streams for real-time updates. This template ships a single-node MongoDB 8.0 replica set that initiates itself on the first boot, with keyfile authentication, a volume and a daily `mongodump` backup to a Railway Bucket with retention and a one-variable restore. Uploaded files and avatars go to the same Bucket over S3, so the Rocket.Chat service itself is stateless and can run several replicas, which talk to each other over NATS on the private network. The first administrator is created from Railway variables, the setup wizard is skipped and public sign-up starts disabled, so nobody can claim your workspace before you do.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NATS | `nats:2.15.3-alpine@sha256:558394a23dd3c36f2d3a64b51865fd09908010e80a542cea5e75c2af543ed62a` | Database |
| Rocket.Chat | `rocketchat/rocket.chat:8.9.1@sha256:180984d4a2b0e9348484f662cf9c34f549aacbe744e0ad907ccb871e85475f0d` | Web service |
| MongoDB Backup | [baranberkay96/rocketchat-railway](https://github.com/baranberkay96/rocketchat-railway) (branch: main) (root: /services/backup) | Worker |
| MongoDB | [baranberkay96/rocketchat-railway](https://github.com/baranberkay96/rocketchat-railway) (branch: main) (root: /services/mongodb) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Rocket.Chat | 3000 | Port Rocket.Chat listens on (Railway's healthcheck and domain use it). |
| `ROOT_URL` | Rocket.Chat | - | Public URL of the workspace. Update it when you add a custom domain. |
| `MONGO_URL` | Rocket.Chat | - | MongoDB replica-set URL with the rocketchat database (private network). |
| `ADMIN_NAME` | Rocket.Chat | Administrator | Display name of the first administrator. |
| `ADMIN_PASS` | Rocket.Chat | - | Password of the first administrator. Only used on the first boot; change it later in your account settings. |
| `ADMIN_EMAIL` | Rocket.Chat | admin@example.com | E-mail of the first administrator (change it later in your profile). |
| `TRANSPORTER` | Rocket.Chat | - | NATS message bus between Rocket.Chat instances (lets you add replicas). |
| `DEPLOY_METHOD` | Rocket.Chat | docker | Deployment method reported to Rocket.Chat. |
| `ADMIN_USERNAME` | Rocket.Chat | (secret) | First administrator, created on the first boot while the workspace has no users. |
| `Accounts_RegistrationForm` | Rocket.Chat | Disabled | Initial sign-up mode: Disabled (admins add or invite users), Public or Secret URL. Change it later in Administration > Settings > Accounts. |
| `OVERWRITE_SETTING_Show_Setup_Wizard` | Rocket.Chat | completed | Skip the setup wizard (the administrator is created from these variables). |
| `OVERWRITE_SETTING_FileUpload_S3_Bucket` | Rocket.Chat | - | Railway Bucket for uploads. |
| `OVERWRITE_SETTING_FileUpload_S3_Region` | Rocket.Chat | - | Bucket region. |
| `OVERWRITE_SETTING_FileUpload_S3_BucketURL` | Rocket.Chat | - | Bucket S3 endpoint. |
| `OVERWRITE_SETTING_FileUpload_Storage_Type` | Rocket.Chat | AmazonS3 | Store uploads and avatars in the Railway Bucket (S3). |
| `OVERWRITE_SETTING_FileUpload_S3_Proxy_Avatars` | Rocket.Chat | true | Serve avatars through Rocket.Chat (the bucket stays private). |
| `OVERWRITE_SETTING_FileUpload_S3_Proxy_Uploads` | Rocket.Chat | true | Serve uploads through Rocket.Chat (the bucket stays private). |
| `OVERWRITE_SETTING_FileUpload_S3_AWSAccessKeyId` | Rocket.Chat | - | Bucket access key. |
| `OVERWRITE_SETTING_FileUpload_S3_ForcePathStyle` | Rocket.Chat | false | Railway Buckets use virtual-hosted-style URLs. |
| `OVERWRITE_SETTING_FileUpload_S3_AWSSecretAccessKey` | Rocket.Chat | (secret) | Bucket secret key. |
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
| `MONGOHOST` | MongoDB | - | Private hostname of this database (mongodb.railway.internal), same as Railway's MongoDB. |
| `MONGOPORT` | MongoDB | 27017 | MongoDB port (fixed: mongod always listens on 27017). |
| `MONGOUSER` | MongoDB | - | Root user name for clients and the Data panel. |
| `MONGO_URL` | MongoDB | - | Private connection string (replica set, private network only). Other services reference it as MongoDB.MONGO_URL. |
| `DATABASE_URL` | MongoDB | - | Prisma-style URL with the database name (private network). Set your app's DATABASE_URL to a reference of it. |
| `MONGOPASSWORD` | MongoDB | (secret) | Root password for clients and the Data panel. |
| `MONGO_DATABASE` | MongoDB | rocketchat | Rocket.Chat's database (in DATABASE_URL). |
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

## Configuration

- **Start command:** `nats-server --addr :: --port 4222 --http_port 8222`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 27017
- **Volume:** `/data/db`

**Category:** Other · **Tags:** rocketchat, chat, slack-alternative, team-chat, mongodb · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/rocketchat-8-team-chat)
