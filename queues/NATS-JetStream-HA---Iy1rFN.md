# Deploy NATS JetStream HA on Railway

NATS JetStream cluster with 3 servers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/Iy1rFN)

## About

One-click deployment for a NATS JetStream cluster with three servers. [NATS](https://nats.io) is a fast, secure messaging system built for distributed services, edge workloads, and IoT. It is part of the Cloud Native Computing Foundation (CNCF), with over 40 client language implementations.

Running JetStream in high-availability mode requires at least three server instances so Raft consensus can tolerate a node failure without losing stream or consumer state. Each node uses a unique `SERVER_NAME` paired with its own persistent volume at `JETSTREAM_STORE_DIR` for durable storage, communicating with peers over Railway's private network on port `6222`.

Client services connect over private networking on port `4222`, while HTTP monitoring is available on port `8222`. Be sure to create streams with `replicas: 3` so data replicates across every node.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nats-1 | `ghcr.io/jri98/nats-jetstream-ha:latest` | Database |
| nats-2 | `ghcr.io/jri98/nats-jetstream-ha:latest` | Database |
| nats-3 | `ghcr.io/jri98/nats-jetstream-ha:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SERVER_NAME` | nats-1 | - | Unique name of the server in the cluster. |
| `CLUSTER_ROUTES_SEED` | nats-1 | nats://localhost:6222 | Routes for bootstrapping the cluster. |
| `JETSTREAM_STORE_DIR` | nats-1 | - | Directory for the JetStream store. |
| `SERVER_NAME` | nats-2 | - | Unique name of the server in the cluster. |
| `CLUSTER_ROUTES_SEED` | nats-2 | - | Routes for bootstrapping the cluster. |
| `JETSTREAM_STORE_DIR` | nats-2 | - | Directory for the JetStream store. |
| `SERVER_NAME` | nats-3 | - | Unique name of the server in the cluster. |
| `CLUSTER_ROUTES_SEED` | nats-3 | - | Routes for bootstrapping the cluster. |
| `JETSTREAM_STORE_DIR` | nats-3 | - | Directory for the JetStream store. |

## Configuration

- **Volume:** `/nats`

**Category:** Queues

[View on Railway →](https://railway.com/deploy/Iy1rFN)
