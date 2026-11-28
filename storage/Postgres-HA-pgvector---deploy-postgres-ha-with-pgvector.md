# Deploy Postgres HA pgvector on Railway

Vector search on a highly available Postgres cluster

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-postgres-ha-with-pgvector)

## About

This template deploys a 3-node Postgres 18.6 cluster managed by Patroni, with pgvector installed and a router that sends writes to the primary and similarity reads to replicas.

This template runs a 3-node Postgres 18.6 cluster managed by Patroni and etcd, with pgvector, PostGIS and pg_cron on every node.

Railway handles the containers, private networking and redeploy drain window. Your embeddings stay in ordinary Postgres tables you can query and back up like any other data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pg-2 | `ghcr.io/onepush-dev/postgres-ha-node:18.6@sha256:31e91770e734468e2da836067da77c2d5505425c4e96779fee07c79f69f2f585` | Database |
| pg-1 | `ghcr.io/onepush-dev/postgres-ha-node:18.6@sha256:31e91770e734468e2da836067da77c2d5505425c4e96779fee07c79f69f2f585` | Database |
| Postgres | `ghcr.io/onepush-dev/postgres-ha-router:18.6@sha256:7a01696b8161be78693b957469d63976a796c8d1e721f0c9aca48736743bce98` | Database |
| pg-3 | `ghcr.io/onepush-dev/postgres-ha-node:18.6@sha256:31e91770e734468e2da836067da77c2d5505425c4e96779fee07c79f69f2f585` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | pg-2 | 8008 | Patroni REST API port (8008). |
| `PGHA_NODES` | pg-2 | - | References pg-1 node list. |
| `PATRONI_SCOPE` | pg-2 | - | References pg-1 cluster scope. |
| `PG_SHARED_BUFFERS` | pg-2 | - | References pg-1 shared_buffers. |
| `POSTGRES_PASSWORD` | pg-2 | (secret) | References pg-1.PATRONI_SUPERUSER_PASSWORD. |
| `PATRONI_RESTAPI_PASSWORD` | pg-2 | (secret) | References pg-1 REST API password. |
| `PATRONI_RESTAPI_USERNAME` | pg-2 | (secret) | References pg-1 REST API user. |
| `PATRONI_SUPERUSER_PASSWORD` | pg-2 | (secret) | References pg-1 so every node shares the same superuser password. |
| `PATRONI_SUPERUSER_USERNAME` | pg-2 | (secret) | References pg-1 superuser name. |
| `PATRONI_REPLICATION_PASSWORD` | pg-2 | (secret) | References pg-1 replication password. |
| `PATRONI_REPLICATION_USERNAME` | pg-2 | (secret) | References pg-1 replication user. |
| `PORT` | pg-1 | 8008 | Patroni REST API port (8008). |
| `PGHA_NODES` | pg-1 | - | Comma-separated private domains of all three nodes; built from RAILWAY_PRIVATE_DOMAIN refs. |
| `PATRONI_SCOPE` | pg-1 | pg-ha | Patroni cluster name shared by all nodes (pg-ha). |
| `PG_SHARED_BUFFERS` | pg-1 | 256MB | PostgreSQL shared_buffers (256MB default). |
| `POSTGRES_PASSWORD` | pg-1 | (secret) | Alias of the superuser password; references PATRONI_SUPERUSER_PASSWORD. |
| `PATRONI_RESTAPI_PASSWORD` | pg-1 | (secret) | Password for the Patroni REST API. Generate with ${{secret(32)}} in the template editor. |
| `PATRONI_RESTAPI_USERNAME` | pg-1 | (secret) | Patroni REST API user (patroni). |
| `PATRONI_SUPERUSER_PASSWORD` | pg-1 | (secret) | Postgres superuser password. Canonical secret for the cluster; generate with ${{secret(32)}} in the template editor. |
| `PATRONI_SUPERUSER_USERNAME` | pg-1 | (secret) | Postgres superuser name (postgres). |
| `PATRONI_REPLICATION_PASSWORD` | pg-1 | (secret) | Password for the streaming replication user. Generate with ${{secret(32)}} in the template editor. |
| `PATRONI_REPLICATION_USERNAME` | pg-1 | (secret) | Streaming replication user (replicator). |
| `PORT` | Postgres | 8080 | HTTP healthcheck port (8080). |
| `NODE_1_HOST` | Postgres | - | Private domain of pg-1 for HAProxy backends. |
| `NODE_2_HOST` | Postgres | - | Private domain of pg-2 for HAProxy backends. |
| `NODE_3_HOST` | Postgres | - | Private domain of pg-3 for HAProxy backends. |
| `POSTGRES_DB` | Postgres | - | Alias of PGDATABASE. |
| `DATABASE_URL` | Postgres | - | Private URL to the primary via the router. |
| `POSTGRES_USER` | Postgres | (secret) | Alias of PGUSER. |
| `PGPORT_READONLY` | Postgres | 5433 | Read-only port on the router (5433). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Same as PGPASSWORD for clients that expect POSTGRES_* names. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the Railway TCP proxy (sslmode=require). |
| `DATABASE_URL_READONLY` | Postgres | - | Private URL to replicas via the router (port 5433). |
| `PORT` | pg-3 | 8008 | Patroni REST API port (8008). |
| `PGHA_NODES` | pg-3 | - | References pg-1 node list. |
| `PATRONI_SCOPE` | pg-3 | - | References pg-1 cluster scope. |
| `PG_SHARED_BUFFERS` | pg-3 | - | References pg-1 shared_buffers. |
| `POSTGRES_PASSWORD` | pg-3 | (secret) | References pg-1.PATRONI_SUPERUSER_PASSWORD. |
| `PATRONI_RESTAPI_PASSWORD` | pg-3 | (secret) | References pg-1 REST API password. |
| `PATRONI_RESTAPI_USERNAME` | pg-3 | (secret) | References pg-1 REST API user. |
| `PATRONI_SUPERUSER_PASSWORD` | pg-3 | (secret) | References pg-1 so every node shares the same superuser password. |
| `PATRONI_SUPERUSER_USERNAME` | pg-3 | (secret) | References pg-1 superuser name. |
| `PATRONI_REPLICATION_PASSWORD` | pg-3 | (secret) | References pg-1 replication password. |
| `PATRONI_REPLICATION_USERNAME` | pg-3 | (secret) | References pg-1 replication user. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **TCP Proxies:** 5432

**Category:** Storage

[View on Railway →](https://railway.com/deploy/deploy-postgres-ha-with-pgvector)
