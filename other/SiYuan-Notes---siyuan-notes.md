# Deploy SiYuan Notes on Railway

Private SiYuan knowledge base with a durable workspace and login gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/siyuan-notes)

## About

Deploy SiYuan, the privacy-first, block-based note-taking app and personal knowledge base, with its workspace on a persistent volume and a password-protected gateway in front of it. Write in a Markdown WYSIWYG editor, link and embed blocks, build databases, query your notes with SQL and review flashcards, all from your browser.

[SiYuan](https://github.com/siyuan-note/siyuan) is an open-source (AGPL-3.0) alternative to Notion and Obsidian with block references, two-way links, tags, full-text search, databases, PDF annotation and an AI assistant that works with your own OpenAI-compatible key. This template runs the official SiYuan `v3.8.12` image, pinned to an exact digest, as a private service with its workspace on a 5 GB Railway volume, and puts a Caddy gateway with a generated password in front of it. SiYuan's own lock-screen password is generated too and is required on every new session.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SiYuan | `b3log/siyuan:v3.8.12@sha256:3e1b65ce633e437fed4ed440367d0dc316039b02d4554a47bdda16790b6a973d` | Database |
| SiYuan Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | SiYuan | UTC | Time zone for daily notes and timestamps, for example Europe/Berlin. |
| `PORT` | SiYuan | 6806 | SiYuan kernel port that Railway health-checks; must stay 6806. |
| `SIYUAN_ACCESS_AUTH_CODE` | SiYuan | - | Generated SiYuan lock-screen password (16+ letters, digits, dot, dash or underscore). |
| `PORT` | SiYuan Gateway | 8080 | Public gateway listener. |
| `SIYUAN_UPSTREAM` | SiYuan Gateway | - | Private SiYuan endpoint behind the gateway. |
| `SIYUAN_GATEWAY_PASSWORD` | SiYuan Gateway | (secret) | Generated password for the public Basic Auth login (16 or more characters). |
| `SIYUAN_GATEWAY_USERNAME` | SiYuan Gateway | (secret) | Username for the public Basic Auth login (letters, digits, dot, dash, underscore). |

## Configuration

- **Start command:** `/bin/sh -ec 'case "${SIYUAN_ACCESS_AUTH_CODE:-}" in "" | *[!A-Za-z0-9._-]*) echo "SIYUAN_ACCESS_AUTH_CODE must be set to letters, digits, dot, dash or underscore only; refusing to start" >&2; exit 64;; esac; [ "${#SIYUAN_ACCESS_AUTH_CODE}" -ge 16 ] || { echo "SIYUAN_ACCESS_AUTH_CODE must have 16 or more characters; refusing to start" >&2; exit 64; }; [ -z "${SIYUAN_ACCESS_AUTH_CODE_BYPASS:-}" ] || { echo "SIYUAN_ACCESS_AUTH_CODE_BYPASS would turn the lock screen off; remove it. Refusing to start" >&2; exit 64; }; [ "${PORT:-}" = 6806 ] || { echo "PORT must be 6806, the port the gateway and health check use; refusing to start" >&2; exit 64; }; mkdir -p /siyuan/workspace; exec /opt/siyuan/entrypoint.sh serve --workspace=/siyuan/workspace/ --port=6806 --fixed-port=false'`
- **Healthcheck:** `/api/system/version`
- **Volume:** `/siyuan`
- **Start command:** `/bin/sh -ec '[ "${#SIYUAN_GATEWAY_PASSWORD}" -ge 16 ] || { echo "SIYUAN_GATEWAY_PASSWORD must have 16 or more characters; refusing to start" >&2; exit 64; }; case "${SIYUAN_GATEWAY_PASSWORD}" in *[[:cntrl:]]*) echo "SIYUAN_GATEWAY_PASSWORD must be a single line without control characters; refusing to start" >&2; exit 64;; esac; case "${SIYUAN_GATEWAY_USERNAME:-}" in "" | *[!A-Za-z0-9._-]*) echo "SIYUAN_GATEWAY_USERNAME must be letters, digits, dot, dash or underscore; refusing to start" >&2; exit 64;; esac; case "${SIYUAN_UPSTREAM:-}" in "" | *[!A-Za-z0-9.:-]*) echo "SIYUAN_UPSTREAM must be host:port; refusing to start" >&2; exit 64;; esac; case "${PORT:-}" in "" | *[!0-9]*) echo "PORT must be a number; refusing to start" >&2; exit 64;; esac; SIYUAN_GATEWAY_PASSWORD_HASH="$(printf "%s\n" "$SIYUAN_GATEWAY_PASSWORD" | caddy hash-password)"; export SIYUAN_GATEWAY_PASSWORD_HASH; unset SIYUAN_GATEWAY_PASSWORD; rm -f /tmp/Caddyfile; printf %s "ewoJYWRtaW4gb2ZmCglhdXRvX2h0dHBzIG9mZgoJcGVyc2lzdF9jb25maWcgb2ZmCglzZXJ2ZXJzIHsKCQkjIFJhaWx3YXkncyBlZGdlIGNvbm5lY3RzIGZyb20gMTAwLjY0LjAuMC8xMCBhbmQgcmVwbGFjZXMgdGhlIGNsaWVudCdzIGZvcndhcmRpbmcgaGVhZGVyczoKCQkjIFgtUmVhbC1JUCBpcyB0aGUgY2xpZW50LCBYLUZvcndhcmRlZC1Gb3IgaXMgIjxjbGllbnQ+LCA8ZWRnZSBwdWJsaWMgYWRkcmVzcz4iLiBUYWtlIHRoZQoJCSMgY2xpZW50IGZyb20gWC1SZWFsLUlQIG9ubHkgZnJvbSB0aGF0IHJhbmdlOyBhbnkgb3RoZXIgcGVlciBpcyBpdHMgb3duIGNsaWVudCBhZGRyZXNzLgoJCXRydXN0ZWRfcHJveGllcyBzdGF0aWMgMTAwLjY0LjAuMC8xMAoJCWNsaWVudF9pcF9oZWFkZXJzIFgtUmVhbC1JUAoJfQp9CgojIFNpWXVhbiB0cnVzdHMgZm9yd2FyZGluZyBoZWFkZXJzIG9ubHkgZnJvbSBhIGxvb3BiYWNrIHBlZXIsIGFuZCB0aGUgZ2F0ZXdheSBpcyBuZXZlciBvbmUsIHNvIHRoZXNlCiMgaGVhZGVycyBkbyBub3QgZ3JhbnQgYW55dGhpbmcuIFRoZXkgYXJlIHN0aWxsIG92ZXJ3cml0dGVuIHdpdGggdGhlIG9uZSByZXNvbHZlZCBhZGRyZXNzLCBzbyBTaVl1YW4ncwojIGxvZ3Mgc2hvdyB0aGUgdmlzaXRvciBhbmQgbm8gY2xpZW50LWNob3NlbiB2YWx1ZSByZWFjaGVzIGl0LgooY2xpZW50X2FkZHJlc3MpIHsKCWhlYWRlcl91cCBYLVJlYWwtSVAge2NsaWVudF9pcH0KCWhlYWRlcl91cCBYLUZvcndhcmRlZC1Gb3Ige2NsaWVudF9pcH0KCWhlYWRlcl91cCAtRm9yd2FyZGVkCgloZWFkZXJfdXAgLVgtRm9yd2FyZGVkLUhvc3QKCWhlYWRlcl91cCAtVHJ1ZS1DbGllbnQtSVAKfQoKOnskUE9SVH0gewoJIyBCcm93c2VycyB0aGF0IHNhdyBvbmUgSFRUUFMgYW5zd2VyIHN0b3Agc2VuZGluZyBwbGFpbi1IVFRQIHJlcXVlc3RzLCBzbyBTaVl1YW4ncyBzZXNzaW9uIGNvb2tpZQoJIyAod2hpY2ggaXQgY2Fubm90IG1hcmsgU2VjdXJlIGJlaGluZCBhIHBsYWluLUhUVFAgaG9wKSBuZXZlciB0cmF2ZWxzIHVuZW5jcnlwdGVkLiBCcm93c2VycyBpZ25vcmUKCSMgdGhpcyBoZWFkZXIgb24gcGxhaW4gSFRUUCwgc28gbG9jYWwgdGVzdHMgYXJlIHVuYWZmZWN0ZWQuCgloZWFkZXIgU3RyaWN0LVRyYW5zcG9ydC1TZWN1cml0eSAibWF4LWFnZT0zMTUzNjAwMCIKCgkjIEFub255bW91cyBoZWFsdGggY2hlY2ssIGFuc3dlcmVkIGJ5IFNpWXVhbiBpdHNlbGYgKGl0cyB2ZXJzaW9uKSwgc28gYSBoZWFsdGh5IGdhdGV3YXkgbWVhbnMgYQoJIyByZWFjaGFibGUga2VybmVsLiBOb3RoaW5nIGVsc2UgaXMgYW5vbnltb3VzLgoJQGhlYWx0aCB7CgkJcGF0aCAvaGVhbHRoegoJCW1ldGhvZCBHRVQgSEVBRAoJfQoJaGFuZGxlIEBoZWFsdGggewoJCXJlcXVlc3RfaGVhZGVyIC1BdXRob3JpemF0aW9uCgkJcmV3cml0ZSAqIC9hcGkvc3lzdGVtL3ZlcnNpb24KCQlyZXZlcnNlX3Byb3h5IHskU0lZVUFOX1VQU1RSRUFNfSB7CgkJCWltcG9ydCBjbGllbnRfYWRkcmVzcwoJCX0KCX0KCgkjIEV2ZXJ5dGhpbmcgZWxzZSBuZWVkcyB0aGUgZ2F0ZXdheSBsb2dpbiBiZWZvcmUgaXQgcmVhY2hlcyBTaVl1YW4sIHdoaWNoIHRoZW4gYXNrcyBmb3IgaXRzIG93bgoJIyBhY2Nlc3MgYXV0aCBjb2RlLiBTaVl1YW4gcmVhZHMgQXV0aG9yaXphdGlvbiBhcyBhbiBBUEkgdG9rZW4gb3IgYXMgaXRzIG93biBCYXNpYyBsb2dpbiBhbmQgY291bnRzCgkjIGEgd3Jvbmcgb25lIGFzIGEgZmFpbGVkIGF0dGVtcHQsIHNvIHRoZSBnYXRld2F5IGNyZWRlbnRpYWwgaXMgcmVtb3ZlZCBiZWZvcmUgZm9yd2FyZGluZy4gVGhlCgkjIHB1YmxpYyBIb3N0IGlzIGtlcHQ6IFNpWXVhbiBjb21wYXJlcyB0aGUgYnJvd3NlcidzIE9yaWdpbiB3aXRoIGl0LiBmbHVzaF9pbnRlcnZhbCAtMSBrZWVwcwoJIyBTaVl1YW4ncyBldmVudCBzdHJlYW1zIHVuYnVmZmVyZWQ7IFdlYlNvY2tldCB1cGdyYWRlcyAoL3dzKSBwYXNzIHRocm91Z2guCgloYW5kbGUgewoJCWJhc2ljX2F1dGggYmNyeXB0ICJTaVl1YW4gZ2F0ZXdheSIgewoJCQl7JFNJWVVBTl9HQVRFV0FZX1VTRVJOQU1FfSB7JFNJWVVBTl9HQVRFV0FZX1BBU1NXT1JEX0hBU0h9CgkJfQoJCXJldmVyc2VfcHJveHkgeyRTSVlVQU5fVVBTVFJFQU19IHsKCQkJaGVhZGVyX3VwIC1BdXRob3JpemF0aW9uCgkJCWltcG9ydCBjbGllbnRfYWRkcmVzcwoJCQlmbHVzaF9pbnRlcnZhbCAtMQoJCX0KCX0KfQo=" | base64 -d >/tmp/Caddyfile; export XDG_CONFIG_HOME=/tmp/caddy/config XDG_DATA_HOME=/tmp/caddy/data; exec setpriv --nnp su -p -s /usr/bin/caddy -- nobody run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/siyuan-notes)
