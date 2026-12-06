# Deploy Kafka HA on Railway

Kafka HA: 3-node KRaft cluster with failover and replication.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kafka-ha)

## About

A 3-node Apache Kafka cluster in KRaft mode with replication and automatic failover. Built for production event streaming workloads that need fault-tolerant message brokering.

Kafka HA deploys three combined broker/controller nodes on Railway's private network using KRaft mode — no ZooKeeper required. Each node holds both broker and controller roles, forming a 3-node controller quorum. Topics are replicated across all 3 nodes (replication factor 3, min in-sync replicas 2), so a single node failure does not lose data or interrupt service. Each node has its own persistent volume for partition logs, offsets, and KRaft metadata. The cluster uses a fixed cluster ID for consistency across redeploys. A public TCP proxy with SASL/SCRAM authentication provides secure external access. The private network listener is plaintext for internal Railway services. Health checks run on port 8080 via a built-in HTTP endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kafka-3 | [codestorm-official/kafka-ha](https://github.com/codestorm-official/kafka-ha) | Database |
| kafka-1 | [codestorm-official/kafka-ha](https://github.com/codestorm-official/kafka-ha) | Database |
| kafka-2 | [codestorm-official/kafka-ha](https://github.com/codestorm-official/kafka-ha) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | kafka-3 | 8080 | Health check port |
| `KAFKA_NODE_ID` | kafka-3 | 3 | Unique node ID |
| `KAFKA_DATA_ROOT` | kafka-3 | /var/lib/kafka | Volume mount path |
| `KAFKA_HEAP_OPTS` | kafka-3 | -Xms256m -Xmx1g | JVM heap |
| `KAFKA_CLUSTER_ID` | kafka-3 | MkU3OEVBNTcwNTJENDM2Qk | Fixed cluster ID |
| `KAFKA_PROCESS_ROLES` | kafka-3 | broker,controller | KRaft combined mode |
| `KAFKA_SASL_PASSWORD` | kafka-3 | (secret) | Reference primary's password |
| `KAFKA_SASL_USERNAME` | kafka-3 | (secret) | SASL user for external access |
| `KAFKA_NUM_PARTITIONS` | kafka-3 | 3 | Default partitions per topic |
| `KAFKA_AUTO_CREATE_TOPICS` | kafka-3 | true | Auto-create topics on first produce |
| `KAFKA_LOG_RETENTION_HOURS` | kafka-3 | 168 | 7 days retention |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | kafka-3 | - | All 3 nodes |
| `PORT` | kafka-1 | 8080 | Health check port |
| `KAFKA_NODE_ID` | kafka-1 | 1 | Unique node ID |
| `KAFKA_DATA_ROOT` | kafka-1 | /var/lib/kafka | Volume mount path |
| `KAFKA_HEAP_OPTS` | kafka-1 | -Xms256m -Xmx1g | JVM heap |
| `KAFKA_CLUSTER_ID` | kafka-1 | MkU3OEVBNTcwNTJENDM2Qk | Fixed cluster ID |
| `KAFKA_PROCESS_ROLES` | kafka-1 | broker,controller | KRaft combined mode |
| `KAFKA_SASL_PASSWORD` | kafka-1 | (secret) | Auto-generated password (set on kafka-1, reference on peers) |
| `KAFKA_SASL_USERNAME` | kafka-1 | (secret) | SASL user for external access |
| `KAFKA_NUM_PARTITIONS` | kafka-1 | 3 | Default partitions per topic |
| `KAFKA_AUTO_CREATE_TOPICS` | kafka-1 | true | Auto-create topics on first produce |
| `KAFKA_LOG_RETENTION_HOURS` | kafka-1 | 168 | 7 days retention |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | kafka-1 | - | All 3 nodes |
| `PORT` | kafka-2 | 8080 | Health check port |
| `KAFKA_NODE_ID` | kafka-2 | 2 | Unique node ID |
| `KAFKA_DATA_ROOT` | kafka-2 | /var/lib/kafka | Volume mount path |
| `KAFKA_HEAP_OPTS` | kafka-2 | -Xms256m -Xmx1g | JVM heap |
| `KAFKA_CLUSTER_ID` | kafka-2 | MkU3OEVBNTcwNTJENDM2Qk | Fixed cluster ID |
| `KAFKA_PROCESS_ROLES` | kafka-2 | broker,controller | KRaft combined mode |
| `KAFKA_SASL_PASSWORD` | kafka-2 | (secret) | Reference primary's password |
| `KAFKA_SASL_USERNAME` | kafka-2 | (secret) | SASL user for external access |
| `KAFKA_NUM_PARTITIONS` | kafka-2 | 3 | Default partitions per topic |
| `KAFKA_AUTO_CREATE_TOPICS` | kafka-2 | true | Auto-create topics on first produce |
| `KAFKA_LOG_RETENTION_HOURS` | kafka-2 | 168 | 7 days retention |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | kafka-2 | - | All 3 nodes |

## Configuration

- **Volume:** `/var/lib/kafka`
- **TCP Proxies:** 9094

**Category:** Queues · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/kafka-ha)
