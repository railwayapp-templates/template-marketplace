# Deploy Gigapipe observability on Railway

Protected Gigapipe logs, metrics, traces, and profiles.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gigapipe-observability)

## About

Gigapipe is an open-source polyglot observability service, formerly qryn, that accepts and queries logs, metrics, traces, and profiles through familiar telemetry APIs. This template pairs its embedded explorer and API service with durable ClickHouse storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `clickhouse/clickhouse-server:26.3.70.5-alpine@sha256:ede1f79bb2dd1cd1ecf5717ff308952210ef33c1a212064ae6048a252b071fbc` | Database |
| Gigapipe Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| Gigapipe | `ghcr.io/metrico/gigapipe:v5.6.2@sha256:56870173f42b461ac1b04c8bcf64f0f288fd6ca70d723a490a57a27070b4a063` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClickHouse | 8123 | - |
| `CLICKHOUSE_DB` | ClickHouse | gigapipe | - |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | - |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Generated password for private observability storage. |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 0 | - |
| `PORT` | Gigapipe Gateway | 8080 | - |
| `GATEWAY_CONFIG` | Gigapipe Gateway | {
  admin off
  auto_https off
  persist_config off
}
:8080 {
  handle /healthz {
    rewrite * /ready
    reverse_proxy http://{$UPSTREAM} {
      header_up Authorization "Basic {$GATEWAY_UPSTREAM_AUTH}"
    }
  }
  @protected not path /healthz
  basic_auth @protected bcrypt "gigapipe-gateway" {
    {$GATEWAY_USERNAME} {$GATEWAY_PASSWORD_HASH}
  }
  handle {
    reverse_proxy http://{$UPSTREAM}
  }
} | - |
| `GATEWAY_PASSWORD` | Gigapipe Gateway | (secret) | - |
| `GATEWAY_USERNAME` | Gigapipe Gateway | (secret) | - |
| `PORT` | Gigapipe | 3100 | - |
| `LOG_LEVEL` | Gigapipe | info | - |
| `QRYN_LOGIN` | Gigapipe | (secret) | Username for the explorer and telemetry APIs. |
| `SAMPLES_DAYS` | Gigapipe | 14 | Retention period for logs, metrics, traces, and profiles. |
| `QRYN_PASSWORD` | Gigapipe | (secret) | Generated password for the explorer and telemetry APIs. |
| `CLICKHOUSE_PORT` | Gigapipe | 9000 | - |

## Configuration

- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -ec 'case "${GATEWAY_USERNAME:-}" in ""|*[!A-Za-z0-9_.-]*) echo "GATEWAY_USERNAME must be letters, digits, dot, dash or underscore; refusing to start" >&2; exit 64;; esac; [ -n "${GATEWAY_PASSWORD:-}" ] || { echo "GATEWAY_PASSWORD must be set; refusing to start" >&2; exit 64; }; case "${UPSTREAM:-}" in ""|*[[:space:]]*) echo "UPSTREAM must be the private Gigapipe host:port; refusing to start" >&2; exit 64;; esac; case "${GATEWAY_CONFIG:-}" in *__PASSWORD_HASH__*|"") echo "GATEWAY_CONFIG is empty or still the 1.0.0 template; set it to the 1.0.1 value from template-defaults.json together with this start command" >&2; exit 64;; esac; hash="$(printf "%s\n" "$GATEWAY_PASSWORD" | caddy hash-password)"; auth="$(printf "%s:%s" "$GATEWAY_USERNAME" "$GATEWAY_PASSWORD" | base64 | tr -d "\n")"; [ -n "$hash" ] && [ -n "$auth" ] || { echo "could not derive the gateway credential" >&2; exit 70; }; export GATEWAY_PASSWORD_HASH="$hash" GATEWAY_UPSTREAM_AUTH="$auth"; unset GATEWAY_PASSWORD hash auth; umask 077; mkdir -p /tmp/caddy/config /tmp/caddy/data; printf "%s\n" "$GATEWAY_CONFIG" >/tmp/caddy/Caddyfile; chown -R nobody:nobody /tmp/caddy; export XDG_CONFIG_HOME=/tmp/caddy/config XDG_DATA_HOME=/tmp/caddy/data; exec setpriv --nnp su -p -s /usr/bin/caddy -- nobody run --config /tmp/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -ec '[ -n "${QRYN_LOGIN:-}${GIGAPIPE_LOGIN:-}" ] && [ -n "${QRYN_PASSWORD:-}${GIGAPIPE_PASSWORD:-}" ] || { echo "QRYN_LOGIN and QRYN_PASSWORD must be set; Gigapipe without them accepts every request; refusing to start" >&2; exit 64; }; exec setpriv --nnp su -p -s /gigapipe -- nobody'`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/gigapipe-observability)
