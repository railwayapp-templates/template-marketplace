# Deploy MariaDB HA on Railway

MariaDB Galera: 3-node multi-master cluster with auto-failover.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mariadb-ha)

## About

A 3-node MariaDB Galera cluster with multi-master replication and automatic failover. Built for production workloads that need a MySQL-compatible relational database that survives node failures.

MariaDB HA deploys a 3-node Galera cluster on Railway's private network. All three nodes are active masters — any node accepts reads and writes, and changes are replicated synchronously to all other nodes. Galera uses wsrep (write-set replication) for certification-based replication, ensuring data consistency across the cluster. State Snapshot Transfer (SST) via mariabackup handles full data sync when a new or recovered node joins. Each node has its own persistent volume. The cluster requires a quorum (majority) for operation, so 2 of 3 nodes must be available. The bootstrap node is determined automatically — if no peers are reachable, node 1 bootstraps a new cluster; otherwise it joins the existing one. MariaDB 11.8 LTS includes the Galera library natively, no separate coordination service needed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb-3 | [codestorm-official/mariadb-ha](https://github.com/codestorm-official/mariadb-ha) | Database |
| mariadb-2 | [codestorm-official/mariadb-ha](https://github.com/codestorm-official/mariadb-ha) | Database |
| mariadb-1 | [codestorm-official/mariadb-ha](https://github.com/codestorm-official/mariadb-ha) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | mariadb-3 | 3306 | MariaDB port (Railway health check) |
| `MARIADB_USER` | mariadb-3 | (secret) | Application user (optional) |
| `MARIADB_NODE_ID` | mariadb-3 | 3 | Set to "3" on mariadb-3 |
| `MARIADB_DATABASE` | mariadb-3 | mydb | Database name (optional) |
| `MARIADB_PASSWORD` | mariadb-3 | (secret) | Application password (optional) |
| `MARIADB_LOG_LEVEL` | mariadb-3 | 2 | 0=emergency, 1=alert, 2=critical, 3=error, 4=warning, 5=notice, 6=info, 7=debug |
| `MARIADB_CLUSTER_NAME` | mariadb-3 | galera_cluster | Galera cluster name |
| `MARIADB_ROOT_PASSWORD` | mariadb-3 | (secret) | Shared with bootstrap |
| `MARIADB_CLUSTER_ADDRESS` | mariadb-3 | - | All 3 node domains |
| `PORT` | mariadb-2 | 3306 | MariaDB port (Railway health check) |
| `MARIADB_USER` | mariadb-2 | (secret) | Application user (optional) |
| `MARIADB_NODE_ID` | mariadb-2 | 2 | Set to "3" on mariadb-3 |
| `MARIADB_DATABASE` | mariadb-2 | mydb | Database name (optional) |
| `MARIADB_PASSWORD` | mariadb-2 | (secret) | Application password (optional) |
| `MARIADB_LOG_LEVEL` | mariadb-2 | 2 | 0=emergency, 1=alert, 2=critical, 3=error, 4=warning, 5=notice, 6=info, 7=debug |
| `MARIADB_CLUSTER_NAME` | mariadb-2 | galera_cluster | Galera cluster name |
| `MARIADB_ROOT_PASSWORD` | mariadb-2 | (secret) | Shared with bootstrap |
| `MARIADB_CLUSTER_ADDRESS` | mariadb-2 | - | All 3 node domains |
| `PORT` | mariadb-1 | 3306 | MariaDB port (Railway health check) |
| `MARIADB_USER` | mariadb-1 | (secret) | Application user (optional) |
| `MARIADB_NODE_ID` | mariadb-1 | 1 | Node identifier (1 = bootstrap candidate) |
| `MARIADB_DATABASE` | mariadb-1 | mydb | Database name (optional) |
| `MARIADB_PASSWORD` | mariadb-1 | (secret) | Application password (optional) |
| `MARIADB_LOG_LEVEL` | mariadb-1 | 2 | 0=emergency, 1=alert, 2=critical, 3=error, 4=warning, 5=notice, 6=info, 7=debug |
| `MARIADB_CLUSTER_NAME` | mariadb-1 | galera_cluster | Galera cluster name |
| `MARIADB_ROOT_PASSWORD` | mariadb-1 | (secret) | Auto-generated, shared across cluster |
| `MARIADB_CLUSTER_ADDRESS` | mariadb-1 | - | All 3 node domains |

## Configuration

- **Volume:** `/var/lib/mysql`
- **TCP Proxies:** 3306

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/mariadb-ha)
