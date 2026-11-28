# Deploy Continuwuity Matrix homeserver on Railway

Matrix homeserver with token signup, 443 federation and a RocksDB volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/continuwuity-matrix-homeserver)

## About

Continuwuity is a community-maintained Matrix homeserver written in Rust. It gives you your own federated chat server for end-to-end encrypted rooms, direct messages, and spaces, and works with any Matrix client such as Element or Cinny.

The template runs the official Continuwuity v26.9.4 image, pinned by digest, as one service with an embedded RocksDB database on a 5 GB volume. Your Railway domain becomes the server name. The server answers `/.well-known/matrix/server` with your domain on port 443, so other homeservers federate over normal HTTPS and port 8448 is not needed. Registration always requires a token: the first admin account uses a one-time token printed in the deploy logs, and later accounts use the generated `CONTINUWUITY_REGISTRATION_TOKEN`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Continuwuity | `ghcr.io/continuwuity/continuwuity:v26.9.4@sha256:5f21a556290df5b6eda30c7d695288f5c4b06f9529a64e2cae040297287496c3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8008 | Listener Railway routes the public domain and health check to. |
| `CONTINUWUITY_PORT` | 8008 | Port Continuwuity listens on; keep equal to PORT. |
| `CONTINUWUITY_ADDRESS` | 0.0.0.0 | Bind address inside the container. |
| `TOKIO_WORKER_THREADS` | 4 | Tokio runtime worker threads. Capped so startup does not size thread pools from the host's CPU count. |
| `CONTINUWUITY_SERVER_NAME` | - | Matrix server name in user IDs. Permanent after first boot; set your own domain before the first deploy if you want one. |
| `CONTINUWUITY_DATABASE_PATH` | /var/lib/continuwuity | RocksDB directory on the attached volume. |
| `CONTINUWUITY_SENDER_WORKERS` | 4 | Federation sender workers. |
| `CONTINUWUITY_DB_POOL_WORKERS` | 16 | Database workers used only when no block-device queues are detected. |
| `CONTINUWUITY_ALLOW_FEDERATION` | true | Allow federation with other Matrix homeservers. |
| `CONTINUWUITY_DB_POOL_AFFINITY` | false | Do not pin database workers to host cores the container may not be scheduled on. |
| `CONTINUWUITY_ALLOW_REGISTRATION` | true | Allow account registration; a registration token is always required. |
| `CONTINUWUITY_REGISTRATION_TOKEN` | (secret) | Generated token for new accounts after the first admin account is created. |
| `CONTINUWUITY_WELL_KNOWN__CLIENT` | - | Client base URL served at /.well-known/matrix/client. |
| `CONTINUWUITY_WELL_KNOWN__SERVER` | - | Federation target served at /.well-known/matrix/server; port 443 lets federation work without port 8448. |
| `CONTINUWUITY_DB_POOL_WORKERS_LIMIT` | 1 | Database workers per hardware queue of the volume's block device. Railway volumes expose many queues, so 1 keeps the pool within the container thread limit. |
| `CONTINUWUITY_ROCKSDB_PARALLELISM_THREADS` | 2 | RocksDB background threads for flush and compaction. |

## Configuration

- **Healthcheck:** `/_matrix/client/versions`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/continuwuity`

**Category:** Other

[View on Railway →](https://railway.com/deploy/continuwuity-matrix-homeserver)
