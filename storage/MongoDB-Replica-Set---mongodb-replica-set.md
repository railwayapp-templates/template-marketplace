# Deploy MongoDB Replica Set on Railway

MongoDB 9 HA replica set: automatic failover, stable connection URL, auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mongodb-replica-set)

## About

This template deploys a three-member MongoDB 9 replica set (Primary-Secondary-Secondary) with keyfile authentication, automated failover, and an HAProxy entry point that gives every client one stable connection string — through elections, restarts, and node failures.

Hosting MongoDB as a replica set on Railway gives you a self-healing database: if the primary dies, the remaining members elect a new one within seconds and HAProxy re-routes traffic to it, so your application never changes its connection string. The template creates five services:

- **mongo1, mongo2, mongo3** — data-bearing replica set members (MongoDB 9.0), each with a Railway Volume at `/data/db`. Members authenticate to each other with a shared keyfile; the root user (`mongo`) and password are generated at deploy time.
- **mongo-init** — a one-shot service that waits for all three nodes, runs `rs.initiate()` (idempotent), confirms 1 PRIMARY + 2 SECONDARY, then exits. The image entrypoint detects its role from the `MONGO_PRIMARY_HOST` variable. Delete it after the first successful deployment.
- **mongo-proxy** — an HAProxy edge that health-checks each node's role every 2 seconds and routes connections to the current primary only. One URL survives every failover: `MONGO_PRIVATE_URL` (inside Railway) and `MONGO_PUBLIC_URL` (through the public TCP proxy).

Drivers that handle replica-set failover natively can instead use `REPLICA_SET_PRIVATE_URI` (exposed on mongo1) to talk to the members directly.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mongo1 | `wotonews/mongodb-ha:v9.0.4-2` | Database |
| mongo-init | `wotonews/mongodb-ha:v9.0.4-2` | Database |
| mongo-proxy | `wotonews/mongodb-ha-proxy:v2` | Database |
| mongo2 | `wotonews/mongodb-ha:v9.0.4-2` | Database |
| mongo3 | `wotonews/mongodb-ha:v9.0.4-2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `KEYFILE` | mongo1 | - | Shared cluster keyfile for inter-member authentication — generated once here, referenced by the other nodes. Do not edit. |
| `PROXY_HOST` | mongo1 | - | Private hostname of the HAProxy edge — auto-composed, do not edit. |
| `REPLICA_SET_PRIVATE_URI` | mongo1 | - | Replica set connection string over the private network, for drivers that handle failover natively. Auto-composed, do not edit. |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo1 | (secret) | Root password shared by every node; generated here, referenced by the cluster. Rotate on all three services together. |
| `MONGO_PRIMARY_HOST` | mongo-init | - | Private hostname of mongo1 — auto-composed, do not edit. |
| `MONGO_REPLICA_HOST` | mongo-init | - | Private hostname of mongo2 — auto-composed, do not edit. |
| `MONGO_REPLICA2_HOST` | mongo-init | - | Private hostname of mongo3 — auto-composed, do not edit. |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo-init | (secret) | Inherited from mongo1 — used to authenticate rs.initiate. Do not edit. |
| `MONGO1_HOST` | mongo-proxy | - | Private hostname of mongo1 — auto-composed, do not edit. |
| `MONGO2_HOST` | mongo-proxy | - | Private hostname of mongo2 — auto-composed, do not edit. |
| `MONGO3_HOST` | mongo-proxy | - | Private hostname of mongo3 — auto-composed, do not edit. |
| `MONGO_PUBLIC_URL` | mongo-proxy | - | Single stable connection string through the public TCP proxy, routed to the current primary — auto-composed, do not edit. |
| `MONGO_PRIVATE_URL` | mongo-proxy | - | Single stable connection string over the private network, routed to the current primary — auto-composed, do not edit. |
| `KEYFILE` | mongo2 | - | Inherited from mongo1 — the keyfile must be identical on every member. Do not edit. |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo2 | (secret) | Inherited from mongo1 so every node shares the same root user — do not edit. |
| `KEYFILE` | mongo3 | - | Inherited from mongo1 — the keyfile must be identical on every member. Do not edit. |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo3 | (secret) | Inherited from mongo1 so every node shares the same root user — do not edit. |

## Configuration

- **Volume:** `/data/db`
- **TCP Proxies:** 27017

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mongodb-replica-set)
