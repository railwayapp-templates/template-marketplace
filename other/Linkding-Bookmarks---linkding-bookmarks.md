# Deploy Linkding Bookmarks on Railway

Linkding bookmark manager with HTML page snapshots and a generated admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linkding-bookmarks)

## About

Linkding is a minimal, fast, self-hosted bookmark manager with tags, full-text search, a REST API, browser extensions and HTML snapshots of the pages you save. This template runs the official Linkding 1.47.0 `plus` image, pinned by digest, with a generated superuser and a volume that keeps your bookmarks and their snapshots.

The template deploys one Linkding service with a 5,000 MB volume at `/etc/linkding/data`, which holds the SQLite database, HTML snapshots, uploads, favicons and the session key. Sign in as `admin` with the generated `LD_SUPERUSER_PASSWORD` from the service's Variables tab; Linkding creates that account on the first boot and has no public sign-up. Keep the variable set, and keep Linkding in its own project: the snapshot browser opens whatever the pages you bookmark load. A background worker in the same container creates an HTML snapshot of each new bookmark with the bundled Chromium, so a page stays readable after it changes or goes offline.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Linkding | `sissbruecker/linkding:1.47.0-plus@sha256:1ba3d9ebb8be8944f771acd9bdf75d3a5d192e1fca779fe005a02fe2b798958a` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9090 | Listener Railway routes the public domain and health check to; keep equal to LD_SERVER_PORT. |
| `LD_SERVER_PORT` | 9090 | Port Linkding's uWSGI web server listens on. |
| `LD_SUPERUSER_NAME` | admin | Username of the superuser Linkding creates on first boot. Letters, digits and . _ @ + - only. |
| `LD_SUPERUSER_PASSWORD` | (secret) | Generated superuser password, used only when the account is created. Keep it set (16+ characters) or the service refuses to start; changing it later does not change the login. |

## Configuration

- **Start command:** `/bin/bash -ec 'trap "exit 143" TERM INT; export LC_ALL=C; name="${LD_SUPERUSER_NAME:-}"; case "$name" in ""|*[!A-Za-z0-9._@+-]*) echo "Linkding refused to start: LD_SUPERUSER_NAME must be set to letters, digits and . _ @ + - only" >&2; exit 64 ;; esac; n=$(printf %s "${LD_SUPERUSER_PASSWORD:-}" | LC_ALL=C.UTF-8 wc -m) || n=0; if ! [ "$n" -ge 16 ] 2>/dev/null; then echo "Linkding refused to start: LD_SUPERUSER_PASSWORD must stay set to 16 or more characters" >&2; exit 64; fi; case "${LD_ENABLE_AUTH_PROXY:-}" in True|true|1) if [ -n "${RAILWAY_PUBLIC_DOMAIN:-}" ]; then echo "Linkding refused to start: LD_ENABLE_AUTH_PROXY trusts a request header that anyone can send to a public domain" >&2; exit 64; fi ;; esac; cd /etc/linkding; printf "%s\n" "SECURE_PROXY_SSL_HEADER = (\"HTTP_X_FORWARDED_PROTO\", \"https\")" "SESSION_COOKIE_SECURE = True" "CSRF_COOKIE_SECURE = True" > bookmarks/settings/custom.py; mkdir -p data; python manage.py generate_secret_key; python manage.py migrate --no-input; python manage.py create_initial_superuser; exec env -u LD_SUPERUSER_PASSWORD ./bootstrap.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/etc/linkding/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/linkding-bookmarks)
