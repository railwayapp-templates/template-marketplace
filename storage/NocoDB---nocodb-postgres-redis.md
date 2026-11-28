# Deploy NocoDB on Railway

Self-hosted NocoDB on Postgres and Redis. A no-code Airtable alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nocodb-postgres-redis)

## About

![NocoDB logo](https://raw.githubusercontent.com/nocodb/nocodb/develop/packages/nc-gui/assets/img/brand/nocodb-full.png)

NocoDB turns a PostgreSQL database into a collaborative spreadsheet that anyone on your team can use, with **65,000+ GitHub stars** and grid, gallery, kanban, calendar and form views on top of real SQL tables. This template runs NocoDB with PostgreSQL and Redis on Railway, wired together over the private network, with a persistent volume for attachments. Airtable bills $20 per editor per month on Team and caps its free plan at 1,000 records per base. Self-hosted NocoDB has no record cap and no seat fees, and costs around $5–10/month on Railway for a small team.

---

NocoDB is a no-code database platform. Instead of a hosted proprietary store, it keeps every row in a SQL database you control and gives you a spreadsheet interface on top. People who have never written SQL can build tables, link records between them, add lookups, rollups and formulas, and share forms or read-only views with clients. Developers get an auto-generated REST API and Swagger docs for every table, plus API tokens and webhooks for integrations.

A production NocoDB install needs the app server, a reliable PostgreSQL database, a cache, persistent storage for uploads, HTTPS, and a public URL for invite emails and shared links. On a VPS that means Docker Compose, a reverse proxy, TLS certificates and your own backups.

On Railway, the stack starts with one click. Postgres and Redis run on the private network, HTTPS is automatic, and every service keeps its data on a volume across redeploys. Because the data lives in standard Postgres, you can also query it directly with SQL, connect BI tools like Metabase, or back it up with `pg_dump`. NocoDB doesn't lock you in.

Typical cost: **~$5–10/month** on Railway for a small team, including the database and cache. The Railway Hobby plan is $5/month and includes $5 of usage. Busy instances with many users or large attachments use more, and Pro ($20/month) suits teams that need more resources or SMTP email.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2.1` | Database |
| NocoDB | `nocodb/nocodb` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `REDISHOST` | Redis | - | Private hostname of Redis on Railway's internal network. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis ACL username. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `NC_DB` | NocoDB | - | Postgres connection for NocoDB metadata and your tables (private network). |
| `NC_REDIS_URL` | NocoDB | - | Redis connection NocoDB uses for caching and background jobs. |
| `NC_PUBLIC_URL` | NocoDB | - | Public URL of NocoDB, used in invite emails and shared view links. |
| `NC_AUTH_JWT_SECRET` | NocoDB | (secret) | Signs login tokens. Generated; changing it logs everyone out. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | NocoDB | true | Lets the Alpine-based image resolve Railway private (IPv6) hostnames. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Volume:** `/usr/app/data/`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/nocodb-postgres-redis)
