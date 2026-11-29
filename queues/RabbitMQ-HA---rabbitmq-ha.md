# Deploy RabbitMQ HA on Railway

RabbitMQ HA cluster: 3-node quorum with failover, no ZooKeeper.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rabbitmq-ha)

## About

A 3-node RabbitMQ cluster with quorum queues, automatic failover, and no ZooKeeper. Built for production workloads that need a message broker that survives node failures.

RabbitMQ HA deploys three clustered broker nodes on Railway's private IPv6 network. Quorum queues replicate data across all three nodes using Raft consensus, so a single node failure does not lose messages or stop processing. The cluster forms automatically: one node acts as the seed, and the other two join it on first boot. Subsequent deploys restart all nodes together, and each node recovers its own data from its persistent volume. The management UI runs on port 15672 with password authentication, and AMQP traffic is available on port 5672 via Railway's TCP proxy for external clients. Prometheus metrics are exposed on port 15692 for monitoring. No external coordination service is required — RabbitMQ 4 uses Khepri for metadata storage and quorum queues for data replication natively.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rabbitmq-3 | [codestorm-official/rabbitmq-ha](https://github.com/codestorm-official/rabbitmq-ha) | Database |
| rabbitmq-2 | [codestorm-official/rabbitmq-ha](https://github.com/codestorm-official/rabbitmq-ha) | Database |
| rabbitmq-1 | [codestorm-official/rabbitmq-ha](https://github.com/codestorm-official/rabbitmq-ha) | TCP service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | rabbitmq-3 | 15692 | Prometheus metrics port for Railway health check |
| `RABBITMQ_SEED_NODE` | rabbitmq-3 | - | Seed node domain |
| `RABBITMQ_CLUSTER_NAME` | rabbitmq-3 | rabbitmq | Shown in management UI |
| `RABBITMQ_DEFAULT_PASS` | rabbitmq-3 | - | Auto-generated password (first boot only) |
| `RABBITMQ_DEFAULT_USER` | rabbitmq-3 | (secret) | First administrator (fixed) |
| `RABBITMQ_CLUSTER_NODES` | rabbitmq-3 | - | All 3 node domains |
| `RABBITMQ_DISK_FREE_LIMIT` | rabbitmq-3 | 500MB | Free space on volume before blocking publishers |
| `RABBITMQ_DEFAULT_QUEUE_TYPE` | rabbitmq-3 | quorum | Default queue type (quorum recommended) |
| `RABBITMQ_PARTITION_HANDLING` | rabbitmq-3 | pause_minority | Cluster partition behavior |
| `RABBITMQ_ERLANG_COOKIE_VALUE` | rabbitmq-3 | - | Shared with seed |
| `RABBITMQ_MEMORY_HIGH_WATERMARK` | rabbitmq-3 | 0.6 | Fraction of container memory before blocking publishers |
| `PORT` | rabbitmq-2 | 15692 | Prometheus metrics port for Railway health check |
| `RABBITMQ_SEED_NODE` | rabbitmq-2 | - | Seed node domain |
| `RABBITMQ_CLUSTER_NAME` | rabbitmq-2 | rabbitmq | Shown in management UI |
| `RABBITMQ_DEFAULT_PASS` | rabbitmq-2 | - | Auto-generated password (first boot only) |
| `RABBITMQ_DEFAULT_USER` | rabbitmq-2 | (secret) | First administrator (fixed) |
| `RABBITMQ_CLUSTER_NODES` | rabbitmq-2 | - | All 3 node domains |
| `RABBITMQ_DISK_FREE_LIMIT` | rabbitmq-2 | 500MB | Free space on volume before blocking publishers |
| `RABBITMQ_DEFAULT_QUEUE_TYPE` | rabbitmq-2 | quorum | Default queue type (quorum recommended) |
| `RABBITMQ_PARTITION_HANDLING` | rabbitmq-2 | pause_minority | Cluster partition behavior |
| `RABBITMQ_ERLANG_COOKIE_VALUE` | rabbitmq-2 | - | Shared with seed |
| `RABBITMQ_MEMORY_HIGH_WATERMARK` | rabbitmq-2 | 0.6 | Fraction of container memory before blocking publishers |
| `PORT` | rabbitmq-1 | 15692 | Prometheus metrics port for Railway health check |
| `RABBITMQ_CLUSTER_NAME` | rabbitmq-1 | rabbitmq | Shown in management UI |
| `RABBITMQ_DEFAULT_PASS` | rabbitmq-1 | - | Auto-generated password (first boot only) |
| `RABBITMQ_DEFAULT_USER` | rabbitmq-1 | (secret) | First administrator (fixed) |
| `RABBITMQ_CLUSTER_NODES` | rabbitmq-1 | - | All 3 node domains |
| `RABBITMQ_DISK_FREE_LIMIT` | rabbitmq-1 | 500MB | Free space on volume before blocking publishers |
| `RABBITMQ_DEFAULT_QUEUE_TYPE` | rabbitmq-1 | quorum | Default queue type (quorum recommended) |
| `RABBITMQ_PARTITION_HANDLING` | rabbitmq-1 | pause_minority | Cluster partition behavior |
| `RABBITMQ_ERLANG_COOKIE_VALUE` | rabbitmq-1 | - | Generate once on seed |
| `RABBITMQ_MEMORY_HIGH_WATERMARK` | rabbitmq-1 | 0.6 | Fraction of container memory before blocking publishers |

## Configuration

- **Volume:** `/var/lib/rabbitmq`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5672

**Category:** Queues · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/rabbitmq-ha)
