# Deploy Kavita reading server on Railway

Kavita ebook, comic and manga server with browser uploads and storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kavita-reading-ser-1)

## About

Kavita is a self-hosted reading server for ebooks, comics and manga. This template runs Kavita 0.9.1.4 privately, adds a browser upload manager for your library, and puts a password-protected gateway in front of first-time setup and uploads.

Kavita reads books from folders on disk and has no built-in upload, so this template adds [dufs](https://github.com/sigoden/dufs) at `/files/` to upload into the same volume Kavita scans. One 5 GB volume at `/data` holds both the Kavita database (`/data/config`) and your books (`/data/library`), so accounts, libraries, reading progress and files survive restarts and redeploys.

The Caddy gateway is the only public service. It asks for a generated password (`GATEWAY_USERNAME` and `GATEWAY_PASSWORD` on the `Kavita Gateway` service) before anyone can create the first Kavita admin or open the upload manager. Everything else uses Kavita's own login, so the web reader, mobile apps and OPDS feeds work normally.

After deploying: open the domain, create your admin account (the browser asks for the gateway credentials once), upload books at `/files/` in one folder per series, then add a library in Kavita pointing at a folder such as `/data/library/books`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kavita Gateway | `caddy:2.11.9-alpine@sha256:0bbb055bda6793c999bde78b1b5ce3e89f829fb031af2cf50056ea1246559fee` | Web service |
| Kavita | [tech-progress/railway-template-kavita](https://github.com/tech-progress/railway-template-kavita) (branch: release-v1) (root: /) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Kavita Gateway | 8080 | Public gateway listener. |
| `GATEWAY_CONFIG` | Kavita Gateway | {
  admin off
}
:8080 {
  handle /healthz {
    rewrite * /api/health
    reverse_proxy http://__KAVITA__
  }
  @register path /api/account/register /api/account/register/*
  handle @register {
    basic_auth {
      __USERNAME__ __PASSWORD_HASH__
    }
    reverse_proxy http://__KAVITA__ {
      header_up -Authorization
      header_up X-Forwarded-Proto {http.request.header.X-Forwarded-Proto}
    }
  }
  handle /files* {
    basic_auth {
      __USERNAME__ __PASSWORD_HASH__
    }
    reverse_proxy http://__UPLOADS__ {
      header_up -Authorization
    }
  }
  handle {
    reverse_proxy http://__KAVITA__ {
      header_up X-Forwarded-Proto {http.request.header.X-Forwarded-Proto}
    }
  }
} | Pinned Caddy policy: Basic Auth on setup and /files/, Kavita login everywhere else. |
| `KAVITA_UPSTREAM` | Kavita Gateway | - | Private Kavita web and API endpoint. |
| `UPLOAD_UPSTREAM` | Kavita Gateway | - | Private book upload endpoint. |
| `GATEWAY_PASSWORD` | Kavita Gateway | (secret) | Generated password for first-admin setup and the /files/ upload manager. |
| `GATEWAY_USERNAME` | Kavita Gateway | (secret) | Username for first-admin setup and the /files/ upload manager. |
| `PORT` | Kavita | 5000 | Kavita web and API listener used by Railway health checks. |
| `UPLOAD_PORT` | Kavita | 5001 | Private dufs upload server listener reached only through the gateway at /files/. |
| `KAVITA_DATA_DIR` | Kavita | /data | Volume mount holding config/ (Kavita database and settings) and library/ (uploaded books). Must stay /data. |

## Configuration

- **Start command:** `/bin/sh -ec 'case "$GATEWAY_USERNAME" in ""|*[!A-Za-z0-9._-]*) echo "GATEWAY_USERNAME must use letters, digits, dot, dash or underscore." >&2; exit 64;; esac; [ "$(printf "%s" "$GATEWAY_PASSWORD" | wc -c)" -ge 16 ] || { echo "GATEWAY_PASSWORD must have at least 16 characters." >&2; exit 64; }; password_hash="$(printf "%s" "$GATEWAY_PASSWORD" | caddy hash-password)"; unset GATEWAY_PASSWORD; printf "%s\n" "$GATEWAY_CONFIG" | sed -e "s|__USERNAME__|$GATEWAY_USERNAME|g" -e "s|__PASSWORD_HASH__|$password_hash|g" -e "s|__KAVITA__|$KAVITA_UPSTREAM|g" -e "s|__UPLOADS__|$UPLOAD_UPSTREAM|g" >/tmp/Caddyfile; unset GATEWAY_CONFIG; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Python, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/kavita-reading-ser-1)
