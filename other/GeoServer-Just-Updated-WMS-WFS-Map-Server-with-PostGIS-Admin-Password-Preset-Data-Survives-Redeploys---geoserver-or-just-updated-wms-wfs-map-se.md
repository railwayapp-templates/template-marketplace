# Deploy GeoServer | (Just Updated) WMS WFS Map Server with PostGIS, Admin Password Preset, Data Survives Redeploys on Railway

GeoServer WMS/WFS/WMTS map server with a PostGIS spatial database

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/geoserver-or-just-updated-wms-wfs-map-se)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and nothing to fill in: the admin password is generated at deploy time, a PostGIS database is wired in on the private network, and the contract below lists every address, variable name and one script that proves the REST API, the database link and the WMS service work.

GeoServer is the open source Java server for publishing geospatial data as web services. It serves maps over OGC WMS, WMTS and WCS and vector features over WFS, reads PostGIS, GeoTIFF, shapefiles and GeoPackage, and has a web admin UI and a full REST API for configuration.

This template runs two services. `geoserver` is the `kartoza/geoserver` 3.0.2 image (GeoServer 3.0.2 on Tomcat), pinned by digest, with its data directory on a volume at `/opt/geoserver/data_dir`. `postgis` is PostgreSQL 18 with PostGIS 3.6 on its own volume, reachable only on Railway's private network. Layers, styles, workspaces, stores and the admin password all live in the volume, so they survive redeploys.

The admin user is `admin`. Its password comes from `GEOSERVER_ADMIN_PASSWORD`, generated per deploy; the image applies it on every boot, so changing the variable and redeploying changes the password. Proxy headers are on, so the capabilities documents and the admin UI advertise the `https://` address Railway serves. The JVM heap starts at 512 MB and tops out at 1 GB (`INITIAL_MEMORY` and `MAXIMUM_MEMORY` on the `geoserver` service raise it); the service measured about 750 MB resident when idle, so plan for at least 1 GB of memory.

### Agent contract

- Public URL: `GEOSERVER_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN` plus `/geoserver`). The admin UI is at `/web/` under it.
- Private URL: `http://geoserver.railway.internal:8080/geoserver`, exposed as `GEOSERVER_PRIVATE_URL`.
- Credentials: user `admin`, password in `GEOSERVER_ADMIN_PASSWORD`. The database link uses `POSTGIS_HOST` and `POSTGIS_PASSWORD` (user `postgres`, database `railway`, port 5432, private network only).
- Auth: HTTP basic on `/rest/*`; anonymous REST calls get `401`. OGC services (`/wms`, `/wfs`, `/ows`) are open for published layers.
- Health: `GET /geoserver/wms` returns 200 without credentials.
- API: REST under `/geoserver/rest/` (workspaces, datastores, layers, styles); OGC under `/geoserver/WORKSPACE/wms`, `/wfs`, `/wcs`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgis | `ghcr.io/bon5co/postgis-railway:18-3.6@sha256:f4ba5d567abbb7b7c7ddd6f1baa34578c86cb09307941e7f08ff6ec0f3a69809` | Database |
| geoserver | `kartoza/geoserver:3.0.2@sha256:7b0dd1685716be9867c96d1cbe82e6ad8697206892cc605d27e3a353aea7dc55` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgis | (secret) |
| `POSTGIS_PASSWORD` | geoserver | (secret) |
| `GEOSERVER_ADMIN_PASSWORD` | geoserver | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'export GEOSERVER_ADMIN_USER=${GEOSERVER_ADMIN_USER:-admin} INITIAL_MEMORY=${INITIAL_MEMORY:-512M} MAXIMUM_MEMORY=${MAXIMUM_MEMORY:-1G} ACTIVATE_PROXY_HEADERS=true PROXY_BASE_URL_HEADER=true; exec /bin/bash /scripts/entrypoint.sh'`
- **Healthcheck:** `/geoserver/wms`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/geoserver/data_dir`

**Category:** Other

[View on Railway →](https://railway.com/deploy/geoserver-or-just-updated-wms-wfs-map-se)
