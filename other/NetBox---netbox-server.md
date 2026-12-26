# Deploy NetBox on Railway

IPAM and DCIM: IP addresses, racks, devices, cables, circuits + REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/netbox-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/netbox-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=netbox-server)

[NetBox](https://github.com/netbox-community/netbox) is the open-source record of a network: IP addresses and prefixes (IPAM), sites, racks, devices and cables (DCIM), circuits, VLANs, VPNs, virtual machines and who to call about them. Everything in it is also available through a REST API and GraphQL, so scripts and tools like Ansible can read from it. This template runs the NetBox community image, pinned to release 4.7.8, with Postgres and Redis.

- **Yours from the first second.** The administrator is created with a generated password before the site opens. No API token exists until you make one, and visitors who aren't signed in see only the sign-in page and an empty API documentation page.
- **Background work included.** The worker runs next to the web server, so custom scripts, webhooks, bulk imports, data source syncs and the daily clean-up work without another service.
- **Quick first start.** The empty database is part of the image. NetBox's 700 setup migrations, which need about 1 GB of memory and several minutes, don't run on your service.
- **Uploads that stay.** Images, attached files and custom scripts are on a volume, and Postgres and Redis have one each. Both are reachable only inside the project.
- **A page instead of a crash loop.** If a variable is wrong, or Postgres or Redis doesn't answer, the domain says what to fix, and NetBox starts by itself once it answers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12.2-alpine` | Database |
| NetBox | `ghcr.io/two-workspaces/netbox-server:aec758e` | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated at deploy. |
| `PORT` | NetBox | 8080 | Port NetBox listens on; the public domain uses it. Leave as is. |
| `DB_HOST` | NetBox | - | Private address of Postgres; leave as is. |
| `DB_NAME` | NetBox | - | Database name from Postgres; leave as is. |
| `DB_USER` | NetBox | (secret) | Database user from Postgres; leave as is. |
| `TIME_ZONE` | NetBox | UTC | Time zone for dates in NetBox, for example Europe/Berlin. |
| `REDIS_HOST` | NetBox | - | Private address of Redis; leave as is. |
| `SECRET_KEY` | NetBox | (secret) | Generated key that signs sessions (50+ characters). A new one signs everybody out. |
| `DB_PASSWORD` | NetBox | (secret) | Database password from Postgres; leave as is. |
| `REDIS_PASSWORD` | NetBox | (secret) | Password from Redis; leave as is. |
| `SUPERUSER_NAME` | NetBox | admin | User name for the first sign-in. Read when NetBox starts; a new name adds another administrator. |
| `SUPERUSER_EMAIL` | NetBox | admin@example.com | Email shown on the administrator's account; read once, when the account is created. |
| `API_TOKEN_PEPPER_1` | NetBox | (secret) | Generated secret mixed into every API token (50+ characters). Keep it: a new one makes all API tokens stop working. |
| `SUPERUSER_PASSWORD` | NetBox | (secret) | Generated password for the first sign-in (12+ characters). A new value here sets the password again, which helps if you are locked out. |
| `CENSUS_REPORTING_ENABLED` | NetBox | false | false sends nothing to NetBox's makers. true reports the version and a random ID when a worker starts. |
| `POSTGRES_DB` | Postgres | netbox | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |

## Configuration

- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --dir /data --appendonly yes --save "" --maxmemory-policy noeviction'`
- **Volume:** `/data`
- **Healthcheck:** `/login/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/netbox-server)
