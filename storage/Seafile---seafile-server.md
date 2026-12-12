# Deploy Seafile on Railway

File sync and share with desktop and mobile clients; Dropbox alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/seafile-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/seafile-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=seafile)

[Seafile](https://github.com/haiwen/seafile) is an open-source file sync and share server, a self-hosted Dropbox or Google Drive: libraries that sync to desktop and mobile clients, share links with passwords and expiry, groups, file history and trash, in-browser previews, and client-side encrypted libraries. This template runs Seafile Community Edition 14 from Seafile Ltd's official image, pinned to a release, on a private MariaDB and Redis, with your admin account created on the first boot.

- **Yours from the first second.** The image would create `me@example.com` / `asecret` if nobody set an admin. This template creates the admin from `INIT_SEAFILE_ADMIN_EMAIL` and a generated `INIT_SEAFILE_ADMIN_PASSWORD` before the site answers, and public sign-up is off: only you and the users you add under System Admin can sign in.
- **Three services.** Seafile (the web app, the file server, background events and nginx in one container), MariaDB with Seafile's three databases, and Redis as the cache. Only Seafile has a public domain.
- **Uploads and downloads through your one domain.** The web app and the file server (`/seafhttp`) share the Railway domain, so the browser, the desktop client and the mobile apps all work without extra ports.
- **Data on a volume.** File blocks, configuration, avatars and logs live on the Seafile volume; accounts, libraries and shares live in MariaDB. Both survive redeploys and upgrades.
- **Secrets generated.** The admin password, the database passwords, the Redis password and the JWT key are generated at deploy.
- **A clear page instead of a crash loop.** If a variable is malformed, the database or Redis is unreachable, or the service has too little memory, your domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:10.11.20` | Database |
| Redis | `redis:8.12.2-alpine` | Database |
| Seafile | [two-workspaces/seafile](https://github.com/two-workspaces/seafile) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Upgrade the system tables after a MariaDB version bump |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password; Seafile uses it once to create its databases |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated |
| `PORT` | Seafile | 80 | Port nginx listens on - leave as is |
| `TIME_ZONE` | Seafile | Etc/UTC | Server time zone, e.g. Europe/Berlin |
| `REDIS_HOST` | Seafile | - | Redis host - private network only, leave as is |
| `REDIS_PORT` | Seafile | 6379 | Redis port - leave as is |
| `ENABLE_SEADOC` | Seafile | false | SeaDoc needs its own sdoc-server service, not included - leave false |
| `CACHE_PROVIDER` | Seafile | redis | Cache backend - leave as is |
| `ENABLE_SEAFDAV` | Seafile | false | Serve WebDAV at /seafdav (true/false) |
| `REDIS_PASSWORD` | Seafile | (secret) | Redis password - wired to the Redis service, leave as is |
| `SEAHUB_WORKERS` | Seafile | auto | Web worker processes, ~100 MB each; auto = 1 under 1.5 GB of memory, else 2 |
| `JWT_PRIVATE_KEY` | Seafile | - | Signs Seafile's internal tokens, generated - don't change it |
| `ENABLE_GO_FILESERVER` | Seafile | true | Use the faster Go file server for uploads and downloads - leave as is |
| `SEAFILE_LOG_TO_STDOUT` | Seafile | true | Send Seafile's logs to the Railway deploy log |
| `SEAFILE_MYSQL_DB_HOST` | Seafile | - | MariaDB host - private network only, leave as is |
| `SEAFILE_MYSQL_DB_PORT` | Seafile | 3306 | MariaDB port - leave as is |
| `SEAFILE_MYSQL_DB_USER` | Seafile | (secret) | Database user Seafile creates on first boot - leave as is |
| `SEAFILE_SERVER_HOSTNAME` | Seafile | - | Public domain only (no https://); set it to your custom domain if you add one, then redeploy |
| `SEAFILE_SERVER_PROTOCOL` | Seafile | https | Railway serves the domain over TLS - leave as https |
| `INIT_SEAFILE_ADMIN_EMAIL` | Seafile | admin@example.com | Admin login email, created on first boot only - change it later in the web UI |
| `SEAFILE_MYSQL_DB_PASSWORD` | Seafile | (secret) | Password for that user, generated - don't change it after the first boot |
| `ENABLE_NOTIFICATION_SERVER` | Seafile | false | The notification server is a separate service, not included - leave false |
| `INIT_SEAFILE_ADMIN_PASSWORD` | Seafile | (secret) | Admin password, set on first boot only - change it later in the web UI |
| `SEAFILE_MYSQL_DB_CCNET_DB_NAME` | Seafile | ccnet_db | Database Seafile creates on first boot - leave as is |
| `SEAFILE_MYSQL_DB_SEAHUB_DB_NAME` | Seafile | seahub_db | Database Seafile creates on first boot - leave as is |
| `INIT_SEAFILE_MYSQL_ROOT_PASSWORD` | Seafile | (secret) | MariaDB root password, used on first boot to create the databases - leave as is |
| `SEAFILE_MYSQL_DB_SEAFILE_DB_NAME` | Seafile | seafile_db | Database Seafile creates on first boot - leave as is |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru'`
- **Healthcheck:** `/api2/ping/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/shared`

**Category:** Storage · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/seafile-server)
