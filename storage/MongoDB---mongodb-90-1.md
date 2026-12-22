# Deploy MongoDB on Railway

MongoDB 9.0 [Sep '26] | Single-node MongoDB9, ready to deploy | Mongo Stable

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mongodb-90-1)

## About

MongoDB 9.0 is a document database that stores data as flexible, JSON-like documents, making it a practical choice for applications that need to evolve their data model quickly.

This template deploys a single-node MongoDB 9.0 database on Railway using the official mongo:9.0.8, pinned by digest image, with persistent storage mounted at /data/db and private networking only. Live verified on Railway on 2026-11-21, and retested on MongoDB 9.0.8: a fresh deploy passed end to end over a TCP proxy — MongoDB 9.0.8 with authentication enabled, an authenticated document round trip, unauthenticated reads and a wrong password rejected, and data intact after a service redeploy on the same volume. The test project was deleted afterwards.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:9.0.8@sha256:b0c835c26e5997413e985000f1013c275377cd9607761c1784d486f6dd620b7f` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MONGOHOST` | - | Railway Private Domain Name. |
| `MONGOPORT` | 27017 | MongoDB Port. |
| `MONGOUSER` | - | Mongodb user. |
| `MONGO_URL` | - | Private URL to connect to MongoDB. |
| `MONGO_HOST` | - | Railway reference variable. |
| `MONGOPASSWORD` | (secret) | Root password. |
| `MONGO_INITDB_ROOT_PASSWORD` | (secret) | Root user password, set during initialization. |
| `MONGO_INITDB_ROOT_USERNAME` | (secret) | User created during initialization, given the root role. |

## Configuration

- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mongodb-90-1)
