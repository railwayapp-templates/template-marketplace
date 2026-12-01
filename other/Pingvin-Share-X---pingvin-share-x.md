# Deploy Pingvin Share X on Railway

Protected Pingvin file sharing with durable uploads and accounts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pingvin-share-x)

## About

Run a private file-sharing service with expiring links, user accounts, share passwords and durable uploads. A generated gateway credential protects the whole site, including first-administrator setup, and Pingvin's own accounts and share controls work behind it.

This template runs Pingvin Share X 2.2.0 on Railway's private network with a 5,000 MB data volume. A Caddy gateway is the only public service: every page, API call and download needs the generated Basic Auth credentials, so people you share files with need them too. Caddy runs without root and checks Pingvin's database-aware health endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Pingvin Share X | `smp46/pingvin-share-x:v2.2.0@sha256:2daf5bc4ea85e29d9480d5e3d25412d66d9e195a5002740b6f766f0aa46ccf5a` | Database |
| Pingvin Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PGID` | Pingvin Share X | 1000 | Non-root application group ID. |
| `PORT` | Pingvin Share X | 3333 | Port of Pingvin's web frontend inside the container; set so Railway's injected PORT cannot move it. |
| `PUID` | Pingvin Share X | 1000 | Non-root application user ID. |
| `TRUST_PROXY` | Pingvin Share X | true | Trust Railway and the authenticated gateway forwarding headers. |
| `BACKEND_PORT` | Pingvin Share X | 8080 | Port of Pingvin's API inside the container. |
| `PORT` | Pingvin Gateway | 8080 | Gateway listen and public port. |
| `UPSTREAM` | Pingvin Gateway | - | Private Pingvin endpoint. |
| `GATEWAY_CONFIG` | Pingvin Gateway | {
  admin off
  auto_https off
  persist_config off
  servers {
    trusted_proxies static 100.64.0.0/10
    client_ip_headers X-Real-IP
  }
}
:{$PORT} {
  handle /healthz {
    rewrite * /api/health
    reverse_proxy {$UPSTREAM}
  }
  handle {
    basic_auth bcrypt "Pingvin Share X" {
      {$GATEWAY_USERNAME} {$GATEWAY_PASSWORD_HASH}
    }
    reverse_proxy {$UPSTREAM} {
      header_up -Authorization
      header_up X-Forwarded-For {client_ip}
      header_up X-Real-IP {client_ip}
      header_up -Forwarded
    }
  }
} | Caddy gateway configuration: Basic Auth on every path except /healthz, private proxying. |
| `GATEWAY_PASSWORD` | Pingvin Gateway | (secret) | Generated gateway Basic Auth password; the gateway refuses fewer than 16 characters or any control character. |
| `GATEWAY_USERNAME` | Pingvin Gateway | (secret) | Gateway Basic Auth username (letters, digits, dot, underscore or hyphen). |

## Configuration

- **Healthcheck:** `/api/health`
- **Volume:** `/opt/app/backend/data`
- **Start command:** `/bin/sh -ec 'case "${GATEWAY_USERNAME:-}${GATEWAY_PASSWORD:-}" in *[[:cntrl:]]*) echo "GATEWAY_USERNAME and GATEWAY_PASSWORD must not contain newlines or other control characters; refusing to start" >&2; exit 64;; esac; case "${GATEWAY_USERNAME:-}" in ""|*[!A-Za-z0-9._-]*) echo "GATEWAY_USERNAME must be letters, digits, dot, underscore or hyphen; refusing to start" >&2; exit 64;; esac; [ "${#GATEWAY_PASSWORD}" -ge 16 ] || { echo "GATEWAY_PASSWORD must have 16 or more characters; refusing to start" >&2; exit 64; }; [ -n "${UPSTREAM:-}" ] && [ -n "${PORT:-}" ] && [ -n "${GATEWAY_CONFIG:-}" ] || { echo "UPSTREAM, PORT and GATEWAY_CONFIG are required; refusing to start" >&2; exit 64; }; GATEWAY_PASSWORD_HASH="$(printf "%s\n" "$GATEWAY_PASSWORD" | caddy hash-password)"; export GATEWAY_PASSWORD_HASH; unset GATEWAY_PASSWORD; printf "%s\n" "$GATEWAY_CONFIG" >/tmp/Caddyfile; export XDG_CONFIG_HOME=/tmp/caddy/config XDG_DATA_HOME=/tmp/caddy/data; exec su -p -s /usr/bin/caddy -- nobody run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/pingvin-share-x)
