# Deploy PostGIS on Railway

PostgreSQL 17 with PostGIS 3.5 for maps, geocoding and spatial queries.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgis-postgres)

## About

![PostgreSQL with the PostGIS spatial extension](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/postgresql.png)

PostGIS turns PostgreSQL into the most widely used open-source spatial database. It adds geometry and geography types, spatial indexes and hundreds of functions for distance, intersection, buffering, projections and geocoding. This template runs the official PostGIS image (PostgreSQL 17 with PostGIS 3.5) on Railway, with the spatial extensions enabled, a generated password and your data on a persistent volume. Supabase's free tier pauses after a week of inactivity and its Pro plan starts at $25/month. A dedicated PostGIS server on Railway costs about $3–8/month and never sleeps.

---

Plain PostgreSQL can't answer "which stores are within 5 km of this customer?" or "which parcels intersect this flood zone?" efficiently. PostGIS can, with GiST spatial indexes and functions like `ST_DWithin`, `ST_Intersects` and `ST_Transform`. Installing it yourself means matching PostGIS, GEOS, PROJ and GDAL versions to your Postgres build, which is where many managed databases fall short or lag behind.

This template uses the PostGIS project's own Docker image, so every library is compiled and tested together. On Railway, you get a persistent volume, a generated password, private networking for your apps, and one-click backups from the volume settings. Unlike serverless databases, it's always on, so there are no cold starts in the middle of a map render.

**Enabling outside access.** The template doesn't expose the database publicly by default. To connect from QGIS, DBeaver or psql on your laptop, open the PostGIS service's **Settings, Networking**, add a **TCP Proxy** on port `5432`, then use `DATABASE_PUBLIC_URL`.

Typical cost: **~$3–8/month** on Railway for a small spatial database, plus storage as your datasets grow. Supabase Pro starts at $25/month, and Neon bills compute by the hour once you pass its free tier.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostGIS | `postgis/postgis:17-3.5` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | postgis_db | Name of the database created on first start, with PostGIS enabled. |
| `DATABASE_URL` | - | Connection string for other services in this project, over the private network. |
| `POSTGRES_USER` | (secret) | Admin user created on first start. |
| `POSTGRES_PASSWORD` | (secret) | Generated password for the admin user. Copy it from here to connect. |
| `DATABASE_PUBLIC_URL` | - | Connection string for tools outside Railway, through the TCP proxy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/postgis-postgres)
