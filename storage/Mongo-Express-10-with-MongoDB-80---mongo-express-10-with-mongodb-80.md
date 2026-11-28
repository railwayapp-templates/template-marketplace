# Deploy Mongo Express 1.0 with MongoDB 8.0 on Railway

MongoDB web admin behind a password login, plus a ready MongoDB 8.0.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mongo-express-10-with-mongodb-80)

## About

Mongo Express is a lightweight web-based admin interface for MongoDB, built with Node.js and Express. This template deploys Mongo Express 1.0 behind a mandatory password login, connected over Railway's private network to a bundled MongoDB 8.0 database, so you can browse collections and edit documents minutes after you deploy.

Mongo Express is a single Node.js process that talks to MongoDB with a connection string and serves a small web UI. It keeps no data of its own. Hosting it safely is mostly about access: the UI can read, edit and drop everything its MongoDB user can, so it must never be reachable without a login, and the database itself should stay off the internet. This template turns on Mongo Express's HTTP basic auth with a generated password (a missing or weak password never falls back to the built-in default), keeps MongoDB on Railway's private network only, waits for MongoDB at start, and pins both images to exact digests.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:8.0.38@sha256:479e85ced54ffb8a40dade1dcde2da2a9ae858515b9415e9cc54bfb8f0575d01` | Database |
| Mongo Express | `mongo-express:1.0.2-20-alpine3.19@sha256:1aae0077525133249133d42980ba23998712a1077e02ac0ac295b50a7a79d550` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGOHOST` | MongoDB | - | Railway private domain name. |
| `MONGOPORT` | MongoDB | 27017 | MongoDB port. |
| `MONGOUSER` | MongoDB | - | MongoDB user. |
| `MONGO_URL` | MongoDB | - | Private connection URL for other services in this project. |
| `MONGOPASSWORD` | MongoDB | (secret) | Root password. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Root password (generated). Set on the first start only. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root user created on the first start. |
| `PORT` | Mongo Express | 8081 | Port Mongo Express listens on; the public domain and the healthcheck use it. |
| `VCAP_APP_HOST` | Mongo Express | :: | Listen address (:: = IPv4 and IPv6). |
| `ME_CONFIG_MONGODB_URL` | Mongo Express | - | MongoDB connection string (private network). Point it at another MongoDB to manage that one. |
| `ME_CONFIG_REQUEST_SIZE` | Mongo Express | 50mb | Largest request body (document edits and imports). |
| `ME_CONFIG_CONNECT_RETRIES` | Mongo Express | 300 | Seconds to wait for MongoDB to accept connections at start. |
| `ME_CONFIG_OPTIONS_READONLY` | Mongo Express | false | true hides every write action (insert, edit, delete, drop). |
| `ME_CONFIG_SITE_COOKIESECRET` | Mongo Express | (secret) | Cookie signing secret (generated). |
| `ME_CONFIG_BASICAUTH_PASSWORD` | Mongo Express | (secret) | Login password, 8-128 characters (generated). Change it here and redeploy to rotate it. |
| `ME_CONFIG_BASICAUTH_USERNAME` | Mongo Express | (secret) | Login user name (HTTP basic auth). |
| `ME_CONFIG_SITE_SESSIONSECRET` | Mongo Express | (secret) | Session secret (generated). |
| `ME_CONFIG_SITE_GRIDFS_ENABLED` | Mongo Express | true | Show GridFS buckets. |
| `ME_CONFIG_MONGODB_ENABLE_ADMIN` | Mongo Express | true | true lists every database the connection user can see (needs an admin user); false shows only the database in the URL. |

## Configuration

- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Start command:** `/bin/bash -c 'set -e; export ME_CONFIG_BASICAUTH=true; U="${ME_CONFIG_BASICAUTH_USERNAME:-}"; if [ -z "$U" ]; then echo "me-start: ME_CONFIG_BASICAUTH_USERNAME is empty, using admin"; export ME_CONFIG_BASICAUTH_USERNAME=admin; fi; P="${ME_CONFIG_BASICAUTH_PASSWORD:-}"; if [ ${#P} -lt 8 ] || [ ${#P} -gt 128 ]; then echo "me-start: WARNING ME_CONFIG_BASICAUTH_PASSWORD must be 8-128 characters (got ${#P}). The login is locked with a random password."; echo "me-start: Fix: set ME_CONFIG_BASICAUTH_PASSWORD to 8-128 characters and redeploy."; export ME_CONFIG_BASICAUTH_PASSWORD="$(head -c 48 /dev/urandom | base64 | tr -dc A-Za-z0-9 | head -c 40)"; fi; unset P; case "${PORT:-}" in ""|*[!0-9]*) echo "me-start: PORT=${PORT:-} is not a number, using 8081"; export PORT=8081 ;; esac; export ME_CONFIG_CONNECT_RETRIES="${ME_CONFIG_CONNECT_RETRIES:-300}"; case "$ME_CONFIG_CONNECT_RETRIES" in ""|*[!0-9]*) export ME_CONFIG_CONNECT_RETRIES=300 ;; esac; W="${ME_CONFIG_MONGODB_URL:-}"; H=""; case "$W" in *,*|mongodb+srv:*|"") ;; *) W=${W#*://}; W=${W%%/*}; W=${W%%[?]*}; W=${W##*@}; H=${W%:*}; P=${W##*:} ;; esac; if [ "$H" = "$W" ]; then P=27017; fi; case "${P:-}" in ""|*[!0-9]*) P=27017 ;; esac; N=0; if [ -n "$H" ]; then echo "me-start: waiting for $H:$P"; until timeout 3 bash -c "exec 6<>/dev/tcp/$H/$P" 2>/dev/null; do N=$((N + 1)); if [ $N -ge $ME_CONFIG_CONNECT_RETRIES ]; then echo "me-start: $H:$P still unreachable after $N attempts, starting anyway"; break; fi; sleep 1; done; fi; echo "me-start: basic auth on (user $ME_CONFIG_BASICAUTH_USERNAME), listening on ${VCAP_APP_HOST:-0.0.0.0}:$PORT"; cd /app; exec /sbin/tini -- node app' me-start`
- **Healthcheck:** `/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage · **Tags:** mongo-express, mongodb, mongo, database, admin

[View on Railway →](https://railway.com/deploy/mongo-express-10-with-mongodb-80)
