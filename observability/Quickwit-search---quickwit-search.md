# Deploy Quickwit search on Railway

Fast log and trace search with authenticated access and durable storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/quickwit-search)

## About

Deploy Quickwit behind an authenticated gateway with private PostgreSQL metadata, durable Railway Bucket index storage, and a persistent Ingest V2 WAL.

Quickwit is an Apache-2.0 search engine built for logs and traces. This template runs its search, indexing, control-plane, metastore, and janitor roles in one private service, while an authenticated gateway provides public UI and REST access.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Quickwit Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| Quickwit | `quickwit/quickwit:0.9.3@sha256:7c3f5061ea7c00921205c295833f152871d057ec1a9e4c9b1d36131dacc420bd` | Database |
| Quickwit PostgreSQL | `postgres:17.12-alpine@sha256:f9cf3e1f0066f0eb0c48707d864f0ac5941e9ff454a072077d97a4d278d07d73` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Quickwit Gateway | 8080 | - |
| `QUICKWIT_PASSWORD` | Quickwit Gateway | (secret) | Generated password required by the public Basic Auth gateway. |
| `QUICKWIT_UPSTREAM` | Quickwit Gateway | - | Private Quickwit REST and UI endpoint. |
| `QUICKWIT_USERNAME` | Quickwit Gateway | (secret) | Username required by the public Basic Auth gateway. |
| `PORT` | Quickwit | 7280 | - |
| `QW_NODE_ID` | Quickwit | quickwit-1 | - |
| `QW_DATA_DIR` | Quickwit | /quickwit/qwdata | - |
| `QW_CLUSTER_ID` | Quickwit | quickwit-railway | - |
| `QW_S3_ENDPOINT` | Quickwit | - | S3-compatible Railway Bucket endpoint. |
| `QW_METASTORE_URI` | Quickwit | - | Private PostgreSQL connection used for index and source metadata. |
| `AWS_ACCESS_KEY_ID` | Quickwit | - | Railway Bucket access key. |
| `QW_LISTEN_ADDRESS` | Quickwit | 0.0.0.0 | - |
| `QW_REST_LISTEN_PORT` | Quickwit | 7280 | - |
| `AWS_SECRET_ACCESS_KEY` | Quickwit | (secret) | Railway Bucket secret key. |
| `QW_ENABLE_OTLP_ENDPOINT` | Quickwit | false | - |
| `QW_DEFAULT_INDEX_ROOT_URI` | Quickwit | - | Railway Bucket prefix used for committed index splits. |
| `QW_ENABLE_JAEGER_ENDPOINT` | Quickwit | false | - |
| `QW_S3_FORCE_PATH_STYLE_ACCESS` | Quickwit | false | - |
| `POSTGRES_DB` | Quickwit PostgreSQL | quickwit | - |
| `POSTGRES_USER` | Quickwit PostgreSQL | (secret) | - |
| `POSTGRES_PASSWORD` | Quickwit PostgreSQL | (secret) | Generated password for the private Quickwit metadata database. |

## Configuration

- **Start command:** `/bin/sh -ec 'case "${QUICKWIT_USERNAME:-}" in ""|*[[:space:]]*) echo "QUICKWIT_USERNAME must be set and contain no spaces, tabs or line breaks; refusing to start" >&2; exit 64;; esac; [ -n "${QUICKWIT_PASSWORD:-}" ] || { echo "QUICKWIT_PASSWORD must be set; refusing to start" >&2; exit 64; }; [ "${#QUICKWIT_PASSWORD}" -ge 16 ] || echo "warning: QUICKWIT_PASSWORD is shorter than 16 characters; replace it with a longer random value" >&2; case "${QUICKWIT_UPSTREAM:-}" in ""|*[[:space:]]*) echo "QUICKWIT_UPSTREAM must be set to the private Quickwit URL without spaces; refusing to start" >&2; exit 64;; esac; case "${PORT:-}" in ""|*[!0-9]*) echo "PORT must be a number; refusing to start" >&2; exit 64;; esac; line_breaks="$(printf "\r\nx")"; line_breaks="${line_breaks%x}"; case "$QUICKWIT_PASSWORD" in *["$line_breaks"]*) echo "warning: QUICKWIT_PASSWORD contains a line break or carriage return, so it is hashed from argv as in v1.0.0; replace it with a single-line value" >&2; QUICKWIT_PASSWORD_HASH="$(caddy hash-password --plaintext "$QUICKWIT_PASSWORD")";; *) QUICKWIT_PASSWORD_HASH="$(printf "%s\n" "$QUICKWIT_PASSWORD" | caddy hash-password)";; esac; export QUICKWIT_PASSWORD_HASH; unset QUICKWIT_PASSWORD line_breaks; printf "%s\n" "{" "admin off" "auto_https off" "persist_config off" "}" ":{\$PORT} {" "handle /healthz {" "respond \"ok\" 200" "}" "handle {" "basic_auth {" "{\$QUICKWIT_USERNAME} {\$QUICKWIT_PASSWORD_HASH}" "}" "reverse_proxy {\$QUICKWIT_UPSTREAM} {" "header_up -Authorization" "}" "}" "}" >/tmp/Caddyfile; export XDG_CONFIG_HOME=/tmp/caddy/config XDG_DATA_HOME=/tmp/caddy/data; exec setpriv --nnp su -p -s /usr/bin/caddy -- nobody run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/usr/bin/bash -ec 'sed -i "s/^#   split_store_max_num_bytes: 100G/  split_store_max_num_bytes: 1G/; s/^# ingest_api:/ingest_api:/; s/^#   max_queue_memory_usage: 2GiB/  max_queue_memory_usage: 512MiB/; s/^#   max_queue_disk_usage: 4GiB/  max_queue_disk_usage: 2GiB/" /quickwit/config/quickwit.yaml; for limit in "  split_store_max_num_bytes: 1G" "  max_queue_memory_usage: 512MiB" "  max_queue_disk_usage: 2GiB"; do grep -qx "$limit" /quickwit/config/quickwit.yaml || { echo "Quickwit config does not contain [$limit]; refusing to start with the image defaults" >&2; exit 70; }; done; mkdir -p /quickwit/qwdata; find /quickwit/qwdata -xdev ! -user 10001 -exec chown -h 10001 {} +; find /quickwit/qwdata -xdev ! -group 10001 -exec chgrp -h 10001 {} +; exec setpriv --reuid=10001 --regid=10001 --clear-groups --inh-caps=-all --ambient-caps=-all --bounding-set=-all --no-new-privs quickwit run'`
- **Healthcheck:** `/health/readyz`
- **Volume:** `/quickwit/qwdata`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/quickwit-search)
