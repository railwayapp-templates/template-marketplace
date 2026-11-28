# Deploy Deploy Redis HA for Sidekiq Jobs on Railway

Sentinel-backed Redis for Ruby Sidekiq job queues

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-redis-ha-for-sidekiq-jobs)

## About

This template deploys a three node Redis 8.10 cluster with Sentinel on each node and a HAProxy router, so Sidekiq keeps running through a primary failover.

This template runs three Redis 8.10.3 nodes, each with a colocated Sentinel on port 26379, plus an HAProxy router with read/write port 6379 and read-only port 6380.

For Sidekiq, point your app at the router's REDIS_URL and set config.redis in both Sidekiq.configure_server and Sidekiq.configure_client.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis-3 | `ghcr.io/onepush-dev/redis-ha-node:8.10.3@sha256:672f6310650c226fdae0acdeff10f4e82dfce7d38096e35a8ec61069588f271e` | Database |
| Redis | `ghcr.io/onepush-dev/redis-ha-router:8.10.3@sha256:a86aacda65af654a1109bf9b154e8cb124ec6e8f273aedb62088103d4a36ff7f` | Database |
| redis-1 | `ghcr.io/onepush-dev/redis-ha-node:8.10.3@sha256:672f6310650c226fdae0acdeff10f4e82dfce7d38096e35a8ec61069588f271e` | Database |
| redis-2 | `ghcr.io/onepush-dev/redis-ha-node:8.10.3@sha256:672f6310650c226fdae0acdeff10f4e82dfce7d38096e35a8ec61069588f271e` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PORT` | redis-3 | - | References redis-1 Redis port. |
| `REDIS_NODES` | redis-3 | - | Private domains of all three nodes, same order as redis-1. |
| `SENTINEL_PORT` | redis-3 | - | References redis-1 Sentinel port. |
| `REDIS_PASSWORD` | redis-3 | (secret) | References redis-1 cluster password. |
| `REDIS_MAXMEMORY` | redis-3 | - | References redis-1 memory limit. |
| `SENTINEL_QUORUM` | redis-3 | - | References redis-1 Sentinel quorum. |
| `REDIS_APPENDONLY` | redis-3 | - | References redis-1 AOF setting. |
| `REDIS_MASTER_NAME` | redis-3 | - | References redis-1 Sentinel master name. |
| `REDIS_MAXMEMORY_POLICY` | redis-3 | - | References redis-1 eviction policy. |
| `SENTINEL_DOWN_AFTER_MS` | redis-3 | - | References redis-1 down-after setting. |
| `SENTINEL_FAILOVER_TIMEOUT_MS` | redis-3 | - | References redis-1 failover timeout. |
| `PORT` | Redis | 8080 | HTTP healthcheck port (8080, /health and /status). |
| `REDISHOST` | Redis | - | Router private domain; always reaches the current primary. |
| `REDISPORT` | Redis | 6379 | Read/write port on the router (6379). |
| `REDISUSER` | Redis | default | Redis ACL user (default). |
| `REDIS_URL` | Redis | - | Private read/write URL for apps in this project. |
| `REDIS_PORT` | Redis | - | Port the router uses to reach the nodes; references redis-1. |
| `NODE_1_HOST` | Redis | - | Private domain of redis-1 for HAProxy backends. |
| `NODE_2_HOST` | Redis | - | Private domain of redis-2 for HAProxy backends. |
| `NODE_3_HOST` | Redis | - | Private domain of redis-3 for HAProxy backends. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for apps expecting Railway Redis names. |
| `REDIS_PASSWORD` | Redis | (secret) | Cluster password; references redis-1.REDIS_PASSWORD. |
| `HAPROXY_MAXCONN` | Redis | 10000 | Maximum client connections on the router (10000). |
| `REDIS_PUBLIC_URL` | Redis | - | Public URL through the Railway TCP proxy (primary). |
| `REDIS_MASTER_NAME` | Redis | - | Sentinel master name for Sentinel-aware clients. |
| `REDIS_READONLY_URL` | Redis | - | Private read-only URL to replicas (port 6380). |
| `REDIS_SENTINEL_HOSTS` | Redis | - | Sentinel host:port list for Sentinel-aware clients. |
| `HAPROXY_CHECK_INTERVAL` | Redis | 1s | How often HAProxy checks each node's role (1s). |
| `HAPROXY_TIMEOUT_CLIENT` | Redis | 30m | Idle client timeout (30m). |
| `HAPROXY_TIMEOUT_SERVER` | Redis | 30m | Idle server timeout (30m). |
| `REDIS_PORT` | redis-1 | 6379 | Redis port on each node (6379). |
| `REDIS_NODES` | redis-1 | - | Private domains of all three nodes; the first one bootstraps as primary. |
| `SENTINEL_PORT` | redis-1 | 26379 | Sentinel port on each node (26379). |
| `REDIS_PASSWORD` | redis-1 | (secret) | Cluster password, generated per deploy; every node and the router reference it. |
| `REDIS_MAXMEMORY` | redis-1 | 0 | Memory limit per node, e.g. 512mb; 0 means no limit. |
| `SENTINEL_QUORUM` | redis-1 | 2 | Sentinels that must agree the primary is down (2 of 3). |
| `REDIS_APPENDONLY` | redis-1 | yes | AOF persistence on the /data volume (yes). |
| `REDIS_MASTER_NAME` | redis-1 | mymaster | Sentinel master name clients use in Sentinel mode (mymaster). |
| `REDIS_MAXMEMORY_POLICY` | redis-1 | noeviction | Eviction policy at the memory limit (noeviction; use allkeys-lru for cache). |
| `SENTINEL_DOWN_AFTER_MS` | redis-1 | 5000 | Milliseconds without replies before a node is marked down (5000). |
| `SENTINEL_FAILOVER_TIMEOUT_MS` | redis-1 | 30000 | Sentinel failover timeout in milliseconds (30000). |
| `REDIS_PORT` | redis-2 | - | References redis-1 Redis port. |
| `REDIS_NODES` | redis-2 | - | Private domains of all three nodes, same order as redis-1. |
| `SENTINEL_PORT` | redis-2 | - | References redis-1 Sentinel port. |
| `REDIS_PASSWORD` | redis-2 | (secret) | References redis-1 cluster password. |
| `REDIS_MAXMEMORY` | redis-2 | - | References redis-1 memory limit. |
| `SENTINEL_QUORUM` | redis-2 | - | References redis-1 Sentinel quorum. |
| `REDIS_APPENDONLY` | redis-2 | - | References redis-1 AOF setting. |
| `REDIS_MASTER_NAME` | redis-2 | - | References redis-1 Sentinel master name. |
| `REDIS_MAXMEMORY_POLICY` | redis-2 | - | References redis-1 eviction policy. |
| `SENTINEL_DOWN_AFTER_MS` | redis-2 | - | References redis-1 down-after setting. |
| `SENTINEL_FAILOVER_TIMEOUT_MS` | redis-2 | - | References redis-1 failover timeout. |

## Configuration

- **Volume:** `/data`
- **Healthcheck:** `/health`
- **TCP Proxies:** 6379

**Category:** Storage

[View on Railway →](https://railway.com/deploy/deploy-redis-ha-for-sidekiq-jobs)
