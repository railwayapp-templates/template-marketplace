# Deploy EMQX HA on Railway

EMQX HA: 3-node MQTT cluster with auto-discovery and failover.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/emqx-ha)

## About

A 3-node EMQX MQTT cluster with automatic failover and built-in clustering. Built for production IoT and messaging workloads that need fault-tolerant MQTT brokering.

EMQX HA deploys three core nodes on Railway's private IPv6 network. EMQX uses Erlang clustering for high availability — nodes form a cluster automatically using static discovery. All three nodes are core nodes (no replicant nodes needed for this size). The cluster handles message routing, session management, and subscription state across all nodes. Each node has its own persistent volume for data and configuration. MQTT clients can connect to any node, and messages are routed within the cluster. The built-in dashboard on port 18083 provides cluster monitoring, client management, and rule configuration. EMQX supports MQTT 3.1, 3.1.1, and 5.0 protocols, plus WebSocket and HTTP APIs. IPv6 is enabled for Erlang distribution and all listeners.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| emqx-2 | [codestorm-official/emqx-ha](https://github.com/codestorm-official/emqx-ha) | Database |
| emqx-1 | [codestorm-official/emqx-ha](https://github.com/codestorm-official/emqx-ha) | TCP service |
| emqx-3 | [codestorm-official/emqx-ha](https://github.com/codestorm-official/emqx-ha) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | emqx-2 | 18083 | Dashboard/health check port |
| `EMQX_DATA_DIR` | emqx-2 | /opt/emqx/data | Volume mount path |
| `EMQX_CLUSTER_NAME` | emqx-2 | emqxcl | EMQX cluster name |
| `EMQX_STATIC_SEEDS` | emqx-2 | - | All 3 node domains |
| `EMQX_DASHBOARD_USER` | emqx-2 | (secret) | Shared with primary |
| `EMQX_DASHBOARD_PASSWORD` | emqx-2 | (secret) | Shared with primary |
| `PORT` | emqx-1 | 18083 | Dashboard/health check port |
| `EMQX_DATA_DIR` | emqx-1 | /opt/emqx/data | Volume mount path |
| `EMQX_CLUSTER_NAME` | emqx-1 | emqxcl | EMQX cluster name |
| `EMQX_STATIC_SEEDS` | emqx-1 | - | All 3 node domains |
| `EMQX_DASHBOARD_USER` | emqx-1 | (secret) | Dashboard username |
| `EMQX_DASHBOARD_PASSWORD` | emqx-1 | (secret) | Auto-generated password (set on emqx-1, reference on peers) |
| `PORT` | emqx-3 | 18083 | Dashboard/health check port |
| `EMQX_DATA_DIR` | emqx-3 | /opt/emqx/data | Volume mount path |
| `EMQX_CLUSTER_NAME` | emqx-3 | emqxcl | EMQX cluster name |
| `EMQX_STATIC_SEEDS` | emqx-3 | - | All 3 node domains |
| `EMQX_DASHBOARD_USER` | emqx-3 | (secret) | Shared with primary |
| `EMQX_DASHBOARD_PASSWORD` | emqx-3 | (secret) | Shared with primary |

## Configuration

- **Volume:** `/opt/emqx/data`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1883

**Category:** Queues · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/emqx-ha)
