# Deploy ClickHouse HA on Railway

2 ClickHouse replicas, 3 Keepers and HAProxy with automatic failover

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-ha-db)

## About

ClickHouse HA is a replicated ClickHouse cluster: two servers that each hold a full copy of the data, three ClickHouse Keeper nodes that coordinate replication, and an HAProxy entry point. If one server goes down, the other keeps answering reads and writes through the same connection string, and the server that was down catches up when it returns.

Hosting a replicated ClickHouse means running the servers, a Keeper quorum for their replication log, and something in front that sends clients only to servers that are up. This template deploys all of it. ClickHouse-1 and ClickHouse-2 are the data replicas, each on its own volume. Keeper-1, Keeper-2 and Keeper-3 form the quorum, so the cluster keeps working with one Keeper down. The "ClickHouse HA" service is HAProxy, running two instances: it probes each replica's health and sends clients to the first replica that answers, moving them to the next one when it stops. Every replica takes reads and writes. Databases are `Replicated`: create your tables with `ENGINE = ReplicatedMergeTree` (it needs no arguments) and a `CREATE TABLE` or an `INSERT` on one replica reaches the other with no `ON CLUSTER` clause. A plain `MergeTree` table is refused, so no table ends up on one server only. You can add replicas later, up to five servers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse-1 | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |
| ClickHouse-2 | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |
| Keeper-1 | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |
| Keeper-2 | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |
| Keeper-3 | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |
| ClickHouse HA | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | ClickHouse-1 | - | Private URL of this replica's HTTP interface. Applications use the one on ClickHouse HA. |
| `CLICKHOUSE_DB` | ClickHouse-1 | railway | Database created on first boot. |
| `CLICKHOUSE_HOST` | ClickHouse-1 | - | Private domain of this replica. |
| `CLICKHOUSE_PORT` | ClickHouse-1 | 8123 | HTTP interface port. |
| `CLICKHOUSE_USER` | ClickHouse-1 | (secret) | User created at boot. |
| `DATABASE_TCP_URL` | ClickHouse-1 | - | Private URL of this replica's native protocol. Applications use the one on ClickHouse HA. |
| `CLICKHOUSE_PASSWORD` | ClickHouse-1 | (secret) | Password of the user. Applied on every boot, so changing it takes a redeploy. |
| `CLICKHOUSE_NATIVE_PORT` | ClickHouse-1 | 9000 | Native protocol port. |
| `CLICKHOUSE_KEEPER_HOSTS` | ClickHouse-1 | - | ClickHouse Keeper nodes the replicas coordinate through. |
| `CLICKHOUSE_KEEPER_PASSWORD` | ClickHouse-1 | (secret) | Secret the replicas authenticate to Keeper with. |
| `CLICKHOUSE_EXTRA_CONFIG_XML` | ClickHouse-1 | - | Extra server configuration. The default switches the high-volume system log tables off; edit it to choose which ones the server writes. |
| `CLICKHOUSE_LOG_RETENTION_DAYS` | ClickHouse-1 | 7 | Days the server keeps the rows of its system log tables, such as the query log. |
| `CLICKHOUSE_REPLICATION_ENABLED` | ClickHouse-1 | true | Runs the server as a replica of the cluster. |
| `CLICKHOUSE_TLS_EXTRA_HOSTNAMES` | ClickHouse-1 | - | More names for the server certificate: the private domain of ClickHouse HA. |
| `CLICKHOUSE_INTERSERVER_PASSWORD` | ClickHouse-1 | (secret) | Secret the replicas authenticate to each other with. |
| `DATABASE_URL` | ClickHouse-2 | - | Private URL of this replica's HTTP interface. Applications use the one on ClickHouse HA. |
| `CLICKHOUSE_DB` | ClickHouse-2 | - | Database created on first boot. |
| `CLICKHOUSE_HOST` | ClickHouse-2 | - | Private domain of this replica. |
| `CLICKHOUSE_PORT` | ClickHouse-2 | - | HTTP interface port. |
| `CLICKHOUSE_USER` | ClickHouse-2 | (secret) | User created at boot. |
| `DATABASE_TCP_URL` | ClickHouse-2 | - | Private URL of this replica's native protocol. Applications use the one on ClickHouse HA. |
| `CLICKHOUSE_CA_HOST` | ClickHouse-2 | - | Replica that signs this one's certificate, so the cluster has one certificate authority. |
| `CLICKHOUSE_PASSWORD` | ClickHouse-2 | (secret) | Password of the user. Applied on every boot, so changing it takes a redeploy. |
| `CLICKHOUSE_NATIVE_PORT` | ClickHouse-2 | - | Native protocol port. |
| `CLICKHOUSE_KEEPER_HOSTS` | ClickHouse-2 | - | ClickHouse Keeper nodes the replicas coordinate through. |
| `CLICKHOUSE_KEEPER_PASSWORD` | ClickHouse-2 | (secret) | Secret the replicas authenticate to Keeper with. |
| `CLICKHOUSE_EXTRA_CONFIG_XML` | ClickHouse-2 | - | Extra server configuration. The default switches the high-volume system log tables off; edit it to choose which ones the server writes. |
| `CLICKHOUSE_REPLICA_JOIN_ONLY` | ClickHouse-2 | true | Joins the databases the first replica registered in Keeper and never registers one itself. |
| `CLICKHOUSE_LOG_RETENTION_DAYS` | ClickHouse-2 | - | Days the server keeps the rows of its system log tables, such as the query log. |
| `CLICKHOUSE_REPLICATION_ENABLED` | ClickHouse-2 | - | Runs the server as a replica of the cluster. |
| `CLICKHOUSE_TLS_EXTRA_HOSTNAMES` | ClickHouse-2 | - | More names for the server certificate: the private domain of ClickHouse HA. |
| `CLICKHOUSE_INTERSERVER_PASSWORD` | ClickHouse-2 | (secret) | Secret the replicas authenticate to each other with. |
| `CLICKHOUSE_MODE` | Keeper-1 | keeper | Runs this service as a ClickHouse Keeper node. |
| `KEEPER_RAFT_HOSTS` | Keeper-1 | - | Keeper nodes, in the same order on every node: a node's Raft id is its position in the list. |
| `CLICKHOUSE_KEEPER_PASSWORD` | Keeper-1 | (secret) | Secret the replicas authenticate to Keeper with. Generated here; the replicas reference it. |
| `CLICKHOUSE_INTERSERVER_PASSWORD` | Keeper-1 | (secret) | Secret the replicas authenticate to each other with. Generated here; the replicas reference it. |
| `CLICKHOUSE_MODE` | Keeper-2 | keeper | Runs this service as a ClickHouse Keeper node. |
| `KEEPER_RAFT_HOSTS` | Keeper-2 | - | Keeper nodes, in the same order on every node: a node's Raft id is its position in the list. |
| `CLICKHOUSE_MODE` | Keeper-3 | keeper | Runs this service as a ClickHouse Keeper node. |
| `KEEPER_RAFT_HOSTS` | Keeper-3 | - | Keeper nodes, in the same order on every node: a node's Raft id is its position in the list. |
| `HOST` | ClickHouse HA | - | Private domain of the cluster, served by HAProxy. |
| `PORT` | ClickHouse HA | 8123 | HTTP interface port. |
| `HOST_PORT` | ClickHouse HA | - | Private host and port of the HTTP interface. |
| `PUBLIC_HOST` | ClickHouse HA | - | Public domain of this service, once it has one. |
| `PUBLIC_PORT` | ClickHouse HA | 443 | Port of the public domain. |
| `DATABASE_URL` | ClickHouse HA | - | Private URL of the HTTP interface, through HAProxy. |
| `CLICKHOUSE_DB` | ClickHouse HA | - | Database created on first boot. |
| `CLICKHOUSE_URL` | ClickHouse HA | - | Same as DATABASE_URL, under the name the standalone template used before. |
| `CLICKHOUSE_HOST` | ClickHouse HA | - | Private domain of the cluster, served by HAProxy. |
| `CLICKHOUSE_MODE` | ClickHouse HA | edge | Runs this service as the HAProxy entry point of the cluster. |
| `CLICKHOUSE_PORT` | ClickHouse HA | 8123 | HTTP interface port. |
| `CLICKHOUSE_USER` | ClickHouse HA | (secret) | User created at boot. |
| `CLICKHOUSE_NODES` | ClickHouse HA | - | Replicas HAProxy routes to. |
| `DATABASE_TCP_URL` | ClickHouse HA | - | Private URL of the native protocol, through HAProxy. |
| `HAPROXY_MAX_CONN` | ClickHouse HA | 10000 | Most connections HAProxy holds at once. |
| `PUBLIC_HOST_PORT` | ClickHouse HA | - | Public host and port, once this service has a public domain. |
| `DATABASE_JDBC_URL` | ClickHouse HA | - | Private JDBC URL, through HAProxy. |
| `HEALTH_CHECK_PORT` | ClickHouse HA | 8080 | Port of this service's health endpoint. |
| `CLICKHOUSE_PASSWORD` | ClickHouse HA | (secret) | Password of the user. It is the first replica's. |
| `PUBLIC_DATABASE_URL` | ClickHouse HA | - | Public URL of the HTTP interface, once this service has a public domain. |
| `CLICKHOUSE_NATIVE_URL` | ClickHouse HA | - | Same as DATABASE_TCP_URL, under the name the standalone template used before. |
| `HAPROXY_TIMEOUT_CHECK` | ClickHouse HA | 3s | Time a replica gets to answer a health check. |
| `CLICKHOUSE_NATIVE_PORT` | ClickHouse HA | 9000 | Native protocol port. |
| `HAPROXY_CHECK_INTERVAL` | ClickHouse HA | 3s | Time between two health checks of a replica. |
| `HAPROXY_TIMEOUT_CLIENT` | ClickHouse HA | 30m | Time a client connection may stay idle. A long query holds it idle until it answers. |
| `HAPROXY_TIMEOUT_SERVER` | ClickHouse HA | 30m | Time a replica may stay silent. A long query holds it silent until it answers. |
| `HAPROXY_TIMEOUT_CONNECT` | ClickHouse HA | 10s | Time HAProxy waits to open a connection to a replica. |
| `PUBLIC_DATABASE_JDBC_URL` | ClickHouse HA | - | Public JDBC URL, once this service has a public domain. |

## Configuration

- **Volume:** `/var/lib/clickhouse`

**Category:** Storage · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/clickhouse-ha-db)
