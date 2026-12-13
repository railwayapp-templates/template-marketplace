# Deploy Redis HA on Railway

Redis HA cluster with colocated Sentinel and HAProxy entry point

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/redis-ha)

## About

# Redis HA

A highly available Redis cluster using:
- **Redis + Sentinel (colocated)** on each node (ports 6379 / 26379)
- **HAProxy** for client connections, routing writes to the node reporting `role:master`

## Architecture

- **Redis-1 (Primary)**: Current master (may change after failover)
- **Redis-2+ (Replicas)**: Streaming replicas that promote on primary loss
- **Redis HA (Edge)**: HAProxy entry point — use this for all client connections

Minimum 3 Redis nodes: Sentinel requires a majority to authorize failover, so a 2-node
cluster split-brains on a symmetric partition. 3 nodes (quorum 2) tolerate 1 node loss.

## Connecting

Use the `REDIS_URL` or `REDIS_PUBLIC_URL` from the "Redis HA" (HAProxy) service.
Do not connect directly to individual Redis nodes.

## Scaling

- **Replicas**: even counts (2/4/6/8) via the cluster overview — the cluster
  totals 3, 5, 7 or 9 Redis nodes, keeping the colocated-Sentinel voter count odd
- Sentinel quorum is `ceil(nodes/2)` - defaults are sized for 3 total nodes

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis HA | `ghcr.io/railwayapp-templates/redis-ha/haproxy:3.2` | Database |
| Redis-1 | `ghcr.io/railwayapp-templates/redis-ha/redis-sentinel:8.4` | Database |
| Redis-2 | `ghcr.io/railwayapp-templates/redis-ha/redis-sentinel:8.4` | Database |
| Redis-3 | `ghcr.io/railwayapp-templates/redis-ha/redis-sentinel:8.4` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PORT` | Redis HA | 6379 |
| `REDISPASSWORD` | Redis HA | (secret) |
| `REDIS_PASSWORD` | Redis HA | (secret) |
| `HAPROXY_MAX_CONN` | Redis HA | 10000 |
| `HAPROXY_TIMEOUT_CHECK` | Redis HA | 3s |
| `HAPROXY_CHECK_INTERVAL` | Redis HA | 3s |
| `HAPROXY_TIMEOUT_CLIENT` | Redis HA | 30m |
| `HAPROXY_TIMEOUT_SERVER` | Redis HA | 30m |
| `HAPROXY_CHECK_DOWNINTER` | Redis HA | 500ms |
| `HAPROXY_CHECK_FASTINTER` | Redis HA | 500ms |
| `HAPROXY_TIMEOUT_CONNECT` | Redis HA | 10s |
| `REDISUSER` | Redis-1 | default |
| `REDIS_PORT` | Redis-1 | 6379 |
| `HEALTH_PORT` | Redis-1 | 8080 |
| `REDISPASSWORD` | Redis-1 | (secret) |
| `SENTINEL_PORT` | Redis-1 | 26379 |
| `REDIS_PASSWORD` | Redis-1 | (secret) |
| `SENTINEL_QUORUM` | Redis-1 | 2 |
| `SENTINEL_ENABLED` | Redis-1 | true |
| `REDIS_MASTER_NAME` | Redis-1 | mymaster |
| `HEALTH_API_PASSWORD` | Redis-1 | (secret) |
| `SENTINEL_DOWN_AFTER_MS` | Redis-1 | 5000 |
| `SENTINEL_FAILOVER_TIMEOUT_MS` | Redis-1 | 30000 |
| `REDISPASSWORD` | Redis-2 | (secret) |
| `SENTINEL_PORT` | Redis-2 | 26379 |
| `REDIS_PASSWORD` | Redis-2 | (secret) |
| `SENTINEL_ENABLED` | Redis-2 | true |
| `HEALTH_API_PASSWORD` | Redis-2 | (secret) |
| `REDISPASSWORD` | Redis-3 | (secret) |
| `SENTINEL_PORT` | Redis-3 | 26379 |
| `REDIS_PASSWORD` | Redis-3 | (secret) |
| `SENTINEL_ENABLED` | Redis-3 | true |
| `HEALTH_API_PASSWORD` | Redis-3 | (secret) |

## Configuration

- **Volume:** `/data`

**Category:** Storage · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/redis-ha)
