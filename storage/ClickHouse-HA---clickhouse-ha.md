# Deploy ClickHouse HA on Railway

ClickHouse HA: replicated analytics with Keeper, no data loss.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-ha)

## About

A replicated ClickHouse cluster with 1 shard, 2 replicas, and a 3-node Keeper ensemble. Built for production analytics workloads that need fault-tolerant columnar storage.

ClickHouse HA deploys a replicated cluster on Railway's private network. Two ClickHouse server nodes store identical data using ReplicatedMergeTree tables, coordinated by a 3-node ClickHouse Keeper ensemble (Raft consensus). A Caddy proxy provides a single public HTTPS endpoint that fails over automatically when a replica goes down. The Keeper ensemble ensures metadata consistency and replication coordination. Each server node has its own persistent volume, and the Keeper ensemble has volumes for coordination logs and snapshots. Tables created with `ON CLUSTER` are automatically replicated across both nodes. ClickHouse stores analytics data in columnar format, enabling fast queries over billions of rows. The proxy routes all traffic to the healthy replica, so a single node failure does not interrupt service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| keeper-1 | [codestorm-official/clickhouse-ha](https://github.com/codestorm-official/clickhouse-ha) (root: keeper/) | Database |
| keeper-2 | [codestorm-official/clickhouse-ha](https://github.com/codestorm-official/clickhouse-ha) (root: keeper/) | Database |
| keeper-3 | [codestorm-official/clickhouse-ha](https://github.com/codestorm-official/clickhouse-ha) (root: keeper/) | Database |
| clickhouse-2 | [codestorm-official/clickhouse-ha](https://github.com/codestorm-official/clickhouse-ha) (root: server/) | Database |
| proxy | [codestorm-official/clickhouse-ha](https://github.com/codestorm-official/clickhouse-ha) (root: proxy/) | Web service |
| clickhouse-1 | [codestorm-official/clickhouse-ha](https://github.com/codestorm-official/clickhouse-ha) (root: server/) | TCP service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | keeper-1 | 9182 | HTTP readiness port for health check |
| `KEEPER_HOSTS` | keeper-1 | - | All 3 keeper domains |
| `KEEPER_TCP_PORT` | keeper-1 | 9181 | Keeper client port (ClickHouse connects here) |
| `KEEPER_LOG_LEVEL` | keeper-1 | information | Log level |
| `KEEPER_RAFT_PORT` | keeper-1 | 9234 | Raft inter-server port |
| `KEEPER_SERVER_ID` | keeper-1 | 1 | Raft id 1 (must match position in KEEPER_HOSTS) |
| `PORT` | keeper-2 | 9182 | HTTP readiness port for health check |
| `KEEPER_HOSTS` | keeper-2 | - | All 3 keeper domains |
| `KEEPER_TCP_PORT` | keeper-2 | 9181 | Keeper client port (ClickHouse connects here) |
| `KEEPER_LOG_LEVEL` | keeper-2 | information | Log level |
| `KEEPER_RAFT_PORT` | keeper-2 | 9234 | Raft inter-server port |
| `KEEPER_SERVER_ID` | keeper-2 | 2 | Raft id 2 (must match position in KEEPER_HOSTS) |
| `PORT` | keeper-3 | 9182 | HTTP readiness port for health check |
| `KEEPER_HOSTS` | keeper-3 | - | All 3 keeper domains |
| `KEEPER_TCP_PORT` | keeper-3 | 9181 | Keeper client port (ClickHouse connects here) |
| `KEEPER_LOG_LEVEL` | keeper-3 | information | Log level |
| `KEEPER_RAFT_PORT` | keeper-3 | 9234 | Raft inter-server port |
| `KEEPER_SERVER_ID` | keeper-3 | 3 | Raft id 3 (must match position in KEEPER_HOSTS) |
| `PORT` | clickhouse-2 | 8123 | HTTP interface (Railway health check) |
| `KEEPER_HOSTS` | clickhouse-2 | - | All 3 keeper domains |
| `CLICKHOUSE_USER` | clickhouse-2 | (secret) | Admin username (default = stock account) |
| `KEEPER_TCP_PORT` | clickhouse-2 | 9181 | Keeper client port |
| `CLICKHOUSE_CLUSTER` | clickhouse-2 | default_cluster | Cluster name for ON CLUSTER queries |
| `CLICKHOUSE_PASSWORD` | clickhouse-2 | (secret) | Password |
| `CLICKHOUSE_REPLICAS` | clickhouse-2 | - | All replica domains |
| `CLICKHOUSE_SHARD_ID` | clickhouse-2 | 01 | Shard id (same for all replicas in this shard) |
| `CLICKHOUSE_LOG_LEVEL` | clickhouse-2 | information | Log level |
| `CLICKHOUSE_REPLICA_ID` | clickhouse-2 | 02 | Replica id (must differ per replica) |
| `CLICKHOUSE_NATIVE_PORT` | clickhouse-2 | 9000 | Native TCP protocol |
| `CLICKHOUSE_INTERSERVER_PORT` | clickhouse-2 | 9009 | Inter-server replication |
| `PORT` | proxy | 8080 | Proxy listen port |
| `USER` | proxy | - | Username |
| `PASSWORD` | proxy | (secret) | Password |
| `CLICKHOUSE_UPSTREAMS` | proxy | - | Failover order |
| `PORT` | clickhouse-1 | 8123 | HTTP interface (Railway health check) |
| `KEEPER_HOSTS` | clickhouse-1 | - | All 3 keeper domains |
| `CLICKHOUSE_USER` | clickhouse-1 | (secret) | Admin username (default = stock account) |
| `KEEPER_TCP_PORT` | clickhouse-1 | 9181 | Keeper client port |
| `CLICKHOUSE_CLUSTER` | clickhouse-1 | default_cluster | Cluster name for ON CLUSTER queries |
| `CLICKHOUSE_PASSWORD` | clickhouse-1 | (secret) | Auto-generated, stored as SHA-256 hash |
| `CLICKHOUSE_REPLICAS` | clickhouse-1 | - | All replica domains |
| `CLICKHOUSE_SHARD_ID` | clickhouse-1 | 01 | Shard id (same for all replicas in this shard) |
| `CLICKHOUSE_LOG_LEVEL` | clickhouse-1 | information | Log level |
| `CLICKHOUSE_REPLICA_ID` | clickhouse-1 | 01 | Replica id (must differ per replica) |
| `CLICKHOUSE_NATIVE_PORT` | clickhouse-1 | 9000 | Native TCP protocol |
| `CLICKHOUSE_INTERSERVER_PORT` | clickhouse-1 | 9009 | Inter-server replication |

## Configuration

- **Volume:** `/var/lib/clickhouse`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 9000

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/clickhouse-ha)
