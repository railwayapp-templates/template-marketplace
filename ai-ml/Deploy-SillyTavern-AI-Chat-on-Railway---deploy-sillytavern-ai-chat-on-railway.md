# Deploy Deploy SillyTavern AI Chat on Railway on Railway

Self-hosted LLM chat and roleplay frontend with user accounts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-sillytavern-ai-chat-on-railway)

## About

This template runs your own SillyTavern 1.19.0 on Railway: one service, the official image, a volume that keeps every character and chat. It suits small groups of friends.

You own the data. Every character card, chat, group chat, persona, lorebook, preset and API key lives on a Railway volume mounted at /home/node/app/data, not on someone else's server.

This template runs the official ghcr.io/sillytavern/sillytavern:1.19.0 image in user-accounts mode, one service, no build step. Railway handles TLS, the public domain, restarts and the volume, so you skip Docker and nginx. Upgrading is a tag change.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SillyTavern | `ghcr.io/sillytavern/sillytavern:1.19.0@sha256:eef27ff0c7961f1a2f488400f581f48ff38f8b910c5d3b8d389138d71791bb14` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PGID` | 1000 | Group id SillyTavern runs as (1000 = node). |
| `PORT` | 8000 | Port the public domain routes to; keep it equal to SILLYTAVERN_PORT. |
| `PUID` | 1000 | User id SillyTavern runs as (1000 = node) instead of root. |
| `ADMIN_PASSWORD` | (secret) | Password of the admin account default-user, generated per deploy and re-applied on every boot. Copy it from this Variables tab to log in. |
| `SILLYTAVERN_PORT` | 8000 | Port SillyTavern listens on (config.yaml port). |
| `SILLYTAVERN_LISTEN` | true | Listen on all interfaces (0.0.0.0) so Railway can reach the server. |
| `SILLYTAVERN_BASICAUTHMODE` | false | Extra HTTP basic-auth prompt off; user accounts already require a login. |
| `SILLYTAVERN_WHITELISTMODE` | false | IP whitelist off; it would block everyone behind Railway's proxy. Accounts protect the instance instead. |
| `SILLYTAVERN_ENABLEUSERACCOUNTS` | true | User accounts with a login page and per-user data; keeps the public URL protected. |
| `SILLYTAVERN_HOSTWHITELIST_SCAN` | false | Don't log a warning for every new Host header (Railway domain, healthcheck, custom domains). |
| `SILLYTAVERN_BROWSERLAUNCH_ENABLED` | false | Don't try to open a desktop browser when the server starts. |
| `SILLYTAVERN_RATELIMITING_PREFERREALIPHEADER` | true | Rate-limit logins per real client IP from Railway's forwarded headers, not per proxy. |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; cd /home/node/app; R=/home/node/app/data/_railway; if [ "$(stat -c %u data)" != 1000 ]; then chown -R 1000:1000 data; echo "volume: data handed to node (uid 1000)"; fi; su-exec node mkdir -p "$R/config" "$R/extensions" "$R/plugins"; for p in config:config plugins:plugins public/scripts/extensions/third-party:extensions; do s="${p%%:*}"; t="$R/${p##*:}"; if [ ! -L "$s" ]; then [ -d "$s" ] && su-exec node cp -an "$s/." "$t/"; rm -rf "$s"; ln -s "$t" "$s"; chown -h 1000:1000 "$s"; fi; done; if [ ! -e config/config.yaml ]; then su-exec node cp default/config.yaml config/config.yaml; echo "config: seeded data/_railway/config/config.yaml from defaults"; fi; if [ -n "$ADMIN_PASSWORD" ]; then H="${ADMIN_HANDLE:-default-user}"; if su-exec node node recover.js "$H" "$ADMIN_PASSWORD" >/dev/null; then echo "accounts: password for $H set from ADMIN_PASSWORD"; else echo "accounts: could not set password for $H" >&2; fi; fi; exec tini -- ./docker-entrypoint.sh'`
- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-sillytavern-ai-chat-on-railway)
