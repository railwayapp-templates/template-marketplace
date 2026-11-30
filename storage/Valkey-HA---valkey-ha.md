# Deploy Valkey HA on Railway

Valkey HA: 3-node Sentinel cluster with auto-failover.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/valkey-ha)

## About

A 3-node Valkey cluster with Sentinel-based automatic failover. Built for production workloads that need a Redis-compatible in-memory data store that survives node failures.

Valkey HA deploys three nodes on Railway's private network, each running both a Valkey server and a Sentinel process. Sentinel monitors the primary, detects failures, and automatically promotes a replica to primary within seconds. All three nodes participate in Sentinel quorum (2 of 3) for failover decisions. Each node has its own persistent volume with AOF (append-only file) persistence, so data survives restarts and redeploys. Valkey is a Redis fork (BSD-licensed, Linux Foundation) with full Redis protocol compatibility — existing Redis clients, libraries, and commands work without modification. The Sentinel announce-ip mechanism ensures proper discovery over Railway's IPv6 private network. A single public TCP proxy provides external access to the current primary.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| valkey-2 | [codestorm-official/valkey-ha](https://github.com/codestorm-official/valkey-ha) | Database |
| valkey-3 | [codestorm-official/valkey-ha](https://github.com/codestorm-official/valkey-ha) | Database |
| valkey-1 | [codestorm-official/valkey-ha](https://github.com/codestorm-official/valkey-ha) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | valkey-2 | 6379 | Railway health check port |
| `VALKEY_PORT` | valkey-2 | 6379 | Valkey (Redis protocol) |
| `SENTINEL_PORT` | valkey-2 | 26379 | Sentinel |
| `VALKEY_NODE_ID` | valkey-2 | 2 | Set to "3" on valkey-3 |
| `VALKEY_PRIMARY` | valkey-2 | - | Initial primary domain |
| `SENTINEL_QUORUM` | valkey-2 | 2 | Quorum (majority of 3) |
| `VALKEY_DATA_DIR` | valkey-2 | /data | Volume mount path |
| `VALKEY_PASSWORD` | valkey-2 | (secret) | Shared with primary |
| `VALKEY_LOG_LEVEL` | valkey-2 | notice | Log level (notice, verbose, debug) |
| `PORT` | valkey-3 | 6379 | Railway health check port |
| `VALKEY_PORT` | valkey-3 | 6379 | Valkey (Redis protocol) |
| `SENTINEL_PORT` | valkey-3 | 26379 | Sentinel |
| `VALKEY_NODE_ID` | valkey-3 | 3 | Set to "3" on valkey-3 |
| `VALKEY_PRIMARY` | valkey-3 | - | Initial primary domain |
| `SENTINEL_QUORUM` | valkey-3 | 2 | Quorum (majority of 3) |
| `VALKEY_DATA_DIR` | valkey-3 | /data | Volume mount path |
| `VALKEY_PASSWORD` | valkey-3 | (secret) | Shared with primary |
| `VALKEY_LOG_LEVEL` | valkey-3 | notice | Log level (notice, verbose, debug) |
| `PORT` | valkey-1 | 6379 | Railway health check port |
| `VALKEY_PORT` | valkey-1 | 6379 | Valkey (Redis protocol) |
| `SENTINEL_PORT` | valkey-1 | 26379 | Sentinel |
| `VALKEY_NODE_ID` | valkey-1 | 1 | Node identifier |
| `VALKEY_PRIMARY` | valkey-1 | - | Points to itself (initial primary) |
| `SENTINEL_QUORUM` | valkey-1 | 2 | Quorum (majority of 3) |
| `VALKEY_DATA_DIR` | valkey-1 | /data | Volume mount path |
| `VALKEY_PASSWORD` | valkey-1 | (secret) | Auto-generated, shared across cluster |
| `VALKEY_LOG_LEVEL` | valkey-1 | notice | Log level (notice, verbose, debug) |

## Configuration

- **Volume:** `/data`
- **TCP Proxies:** 6379

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/valkey-ha)
