# Deploy Metabase HA on Railway

Metabase HA: replicated BI dashboards behind a load balancer.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-ha)

## About

A 2-node Metabase cluster behind a load balancer with a shared PostgreSQL application database. Built for production BI workloads that need high-availability dashboards and analytics.

Metabase HA deploys two stateless Metabase instances behind a Caddy load balancer on Railway's private network. Both instances connect to a shared PostgreSQL database that stores all Metabase metadata — users, dashboards, questions, permissions, and settings. Since Metabase is stateless, any instance can serve any request, and the load balancer distributes traffic with health checks. If one instance goes down, the other continues serving without interruption. The Caddy proxy provides a single public HTTPS endpoint with automatic failover. PostgreSQL persists all application data on a volume. Metabase listens on port 3000 (Jetty) and ignores Railway's injected PORT. The health check at `/api/health` returns 200 only after migrations complete and the web server is ready.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | [codestorm-official/metabase-ha](https://github.com/codestorm-official/metabase-ha) (root: postgres/) | Database |
| metabase-1 | [codestorm-official/metabase-ha](https://github.com/codestorm-official/metabase-ha) (root: metabase/) | Worker |
| metabase-2 | [codestorm-official/metabase-ha](https://github.com/codestorm-official/metabase-ha) (root: metabase/) | Worker |
| proxy | [codestorm-official/metabase-ha](https://github.com/codestorm-official/metabase-ha) (root: proxy/) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | postgres | 5432 | PostgreSQL port |
| `POSTGRES_DB` | postgres | metabaseappdb | Database name |
| `POSTGRES_USER` | postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | postgres | (secret) | Auto-generated password |
| `PORT` | metabase-1 | 3000 | Railway health check port |
| `JAVA_OPTS` | metabase-1 | -Xmx1g | JVM heap (adjust for larger dashboards) |
| `MB_DB_HOST` | metabase-1 | - | PostgreSQL host |
| `MB_DB_PASS` | metabase-1 | - | Shared password (reference) |
| `MB_DB_PORT` | metabase-1 | 5432 | PostgreSQL port |
| `MB_DB_TYPE` | metabase-1 | postgres | Database type |
| `MB_DB_USER` | metabase-1 | (secret) | Database user |
| `MB_SITE_URL` | metabase-1 | - | Public URL (or set manually) |
| `MB_DB_DBNAME` | metabase-1 | metabaseappdb | Database name |
| `MB_JETTY_HOST` | metabase-1 | :: | Dual-stack listen (REQUIRED for proxy reachability) |
| `MB_JETTY_PORT` | metabase-1 | 3000 | Metabase listen port (ignores Railway PORT) |
| `MB_SESSION_SECRET_KEY` | metabase-1 | (secret) | secret key |
| `MB_ENCRYPTION_SECRET_KEY` | metabase-1 | (secret) | Encrypts stored credentials |
| `PORT` | metabase-2 | 3000 | Railway health check port |
| `JAVA_OPTS` | metabase-2 | -Xmx1g | JVM heap (adjust for larger dashboards) |
| `MB_DB_HOST` | metabase-2 | - | PostgreSQL host |
| `MB_DB_PASS` | metabase-2 | - | Shared password (reference) |
| `MB_DB_PORT` | metabase-2 | 5432 | PostgreSQL port |
| `MB_DB_TYPE` | metabase-2 | postgres | Database type |
| `MB_DB_USER` | metabase-2 | (secret) | Database user |
| `MB_SITE_URL` | metabase-2 | - | Public URL (or set manually) |
| `MB_DB_DBNAME` | metabase-2 | metabaseappdb | Database name |
| `MB_JETTY_HOST` | metabase-2 | :: | Dual-stack listen (REQUIRED for proxy reachability) |
| `MB_JETTY_PORT` | metabase-2 | 3000 | Metabase listen port (ignores Railway PORT) |
| `MB_SESSION_SECRET_KEY` | metabase-2 | (secret) | secret key |
| `MB_ENCRYPTION_SECRET_KEY` | metabase-2 | (secret) | Encrypts stored credentials |
| `PORT` | proxy | 8080 | Proxy listen port |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/metabase-ha)
