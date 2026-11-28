# Deploy SurfSense Research on Railway

SurfSense research notebook with document search, cited chat and login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/surfsense-research)

## About

[SurfSense](https://www.surfsense.com) is an open-source, self-hosted alternative to NotebookLM. You upload your documents, SurfSense indexes them, and its chat answers questions from them with citations. It can also turn them into podcasts and reports. This template runs the official SurfSense 2.3.1 image behind a generated password, with all its data on one volume. Source: [github.com/MODSetter/SurfSense](https://github.com/MODSetter/SurfSense).

SurfSense 2.x ships as one container. Inside it are:

- the Python API;
- background workers for document ingest, studio jobs and plugins;
- local model servers (llama.cpp, audio.cpp, sd.cpp);
- Caddy, which serves the web app and checks a session on every request.

This template runs that image, pinned by digest, as one Railway service with a 5 GB volume at `/data`. The volume holds SQLite, uploaded files, the search index and models. The image bundles the BGE Small embedder and Docling parser models, so indexing and search work from the first start.

The template generates a 32-character `SURFSENSE_PASSWORD`. The service refuses to start without a password of 16 or more characters and refuses to turn sign-in off. It runs SurfSense as a non-root user. It also refuses malformed request paths that let anonymous requests past SurfSense 2.3.1's sign-in check on the stock image. Chat needs a model: connect OpenAI, Anthropic, Gemini, OpenRouter or any OpenAI-compatible endpoint after you sign in, or download a local model.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SurfSense | `ghcr.io/modsetter/surfsense:2.3.1@sha256:106baa89d5f79168c1c5e9bce77655d3e99f2950250772a1d41508c04d73a4a0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port of SurfSense's own Caddy, its only listener; Railway routes the domain and health check here. |
| `SURFSENSE_PASSWORD` | (secret) | Generated sign-in password, applied at every start and locked in the app. Keep it set (16+ characters) or the service refuses to start; change it here to rotate it. |

## Configuration

- **Start command:** `/bin/sh -ec 'n=$(printf %s "${SURFSENSE_PASSWORD:-}" | LC_ALL=C.UTF-8 wc -m) || n=0; if ! [ "$n" -ge 16 ]; then echo "SurfSense refused to start: SURFSENSE_PASSWORD must stay set to 16 or more characters" >&2; exit 64; fi; if [ -n "${SURFSENSE_AUTH:-}" ]; then echo "SurfSense refused to start: SURFSENSE_AUTH must stay unset, because the password is all that guards the public domain" >&2; exit 64; fi; if [ -n "${SURFSENSE_TLS:-}${SURFSENSE_DOMAIN:-}" ]; then echo "SurfSense refused to start: Railway terminates HTTPS, so SURFSENSE_TLS and SURFSENSE_DOMAIN must stay unset" >&2; exit 64; fi; if [ "$(id -u)" != 0 ]; then echo "SurfSense refused to start: RAILWAY_RUN_UID must stay 0, so the start command can install its Caddyfile and hand the volume to UID 1000" >&2; exit 64; fi; mkdir -p /app/caddy-railway; cp /app/caddy/routes.caddy /app/caddy/access.caddy /app/caddy/spa.caddy /app/caddy-railway/; printf %s "IyBUaGUgdGVtcGxhdGUncyByZXBsYWNlbWVudCBmb3IgU3VyZlNlbnNlJ3Mgb3duIHBsYWluLUhUVFAgQ2FkZHlmaWxlIChkb2NrZXIvc3VyZnNlbnNlL2NhZGR5L0NhZGR5ZmlsZSkuCiMgVGhlIHN0YXJ0IGNvbW1hbmQgd3JpdGVzIGl0IGJlc2lkZSBjb3BpZXMgb2YgdXBzdHJlYW0ncyByb3V0ZXMuY2FkZHksIGFjY2Vzcy5jYWRkeSBhbmQgc3BhLmNhZGR5LCBhbmQKIyBwb2ludHMgU1VSRlNFTlNFX0xPQ0FMX0NBRERZRklMRSBhdCBpdCwgc28gU3VyZlNlbnNlJ3Mgcm91dGVzIGFuZCBzaWduLWluIHN0YXkgZXhhY3RseSB1cHN0cmVhbSdzLgojCiMgVHdvIGFkZGl0aW9uczoKIwojIDEuIFJlZnVzZSBhIHJlcXVlc3Qgd2hvc2UgZGVjb2RlZCBwYXRoIGhvbGRzICUsID8sICMsIGEgYmFja3NsYXNoIG9yIGEgY29udHJvbCBjaGFyYWN0ZXIsIG9yIGVuZHMgaW4gYQojICAgIHNwYWNlLiBTdXJmU2Vuc2UgMi4zLjEncyBhY2Nlc3MgY2hlY2sgZGVjb2RlcyB0aGUgcmVxdWVzdCBwYXRoIG9uY2UgYW5kIHBhcnNlcyBpdCBhcyBhIFVSTC4gQSBVUkwKIyAgICBwYXJzZXIgZW5kcyB0aGUgcGF0aCBhdCA/IG9yICMsIHJlYWRzIGEgc3RpbGwtZW5jb2RlZCAlMmUlMmUgYXMgIi4uIiwgdHVybnMgXCBpbnRvIC8sIGRyb3BzIHRhYnMgYW5kCiMgICAgbmV3bGluZXMsIGFuZCBzdHJpcHMgdHJhaWxpbmcgc3BhY2VzLiBDYWRkeSByb3V0ZXMgb24gdGhlIGRlY29kZWQgcGF0aCBhbmQgZG9lcyBub25lIG9mIHRoYXQuIFNvCiMgICAgIi9hcGkvaGVhbHRoJTIzLy4uL3dvcmtzcGFjZXMiIGFuZCAiL2FwaS9sbG0vbW9kZWxzL3gvJTI1MmUlMjUyZS8lMjUyZSUyNTJlLyUyNTJlJTI1MmUvaGVhbHRoIiByZWFkIGFzCiMgICAgdGhlIHB1YmxpYyAvYXBpL2hlYWx0aCB0byB0aGUgYWNjZXNzIGNoZWNrIHdoaWxlIENhZGR5IHNlbnQgdGhlbSBpbnRvIHRoZSBBUEksIHdoaWNoIGFuc3dlcmVkIHdpdGhvdXQKIyAgICBhIHNlc3Npb24uIFdpdGhvdXQgdGhlc2UgY2hhcmFjdGVycyB0aGUgdHdvIHJlYWQgdGhlIHBhdGggdGhlIHNhbWUgd2F5LiBUaGUgb25lIGxlZ2l0aW1hdGUgY2FzdWFsdHk6CiMgICAgYSBsb2NhbCBtb2RlbCB3aG9zZSBmaWxlIG5hbWUgY29udGFpbnMgJSBjYW5ub3QgYmUgb3BlbmVkIG9yIGRlbGV0ZWQgZnJvbSB0aGUgYXBwIChyZW5hbWUgdGhlIGZpbGUpLgojCiMgMi4gQmVoaW5kIFJhaWx3YXkncyBlZGdlIChwZWVycyBpbiAxMDAuNjQuMC4wLzEwKSwga2VlcCB0aGUgZWRnZSdzIFgtRm9yd2FyZGVkLVByb3RvIChodHRwcyksIHNvIHRoZQojICAgIHNlc3Npb24gY29va2llIGlzIFNlY3VyZSBhbmQgT0F1dGggY2FsbGJhY2tzIHVzZSBodHRwcywgYW5kIGdpdmUgU3VyZlNlbnNlIHRoZSByZWFsIGNsaWVudCBhZGRyZXNzLgojICAgIFJhaWx3YXkncyBlZGdlIGRpc2NhcmRzIHdoYXQgdGhlIGNsaWVudCBzZW50IGFuZCB3cml0ZXMgWC1SZWFsLUlQOiA8Y2xpZW50PiBhbmQgWC1Gb3J3YXJkZWQtRm9yOgojICAgIDxjbGllbnQ+LCA8dGhlIGVkZ2UncyBvd24gcHVibGljIGFkZHJlc3MsIHdoaWNoIHZhcmllcyBieSBlZGdlIG5vZGU+LiBTdXJmU2Vuc2UncyBhY2Nlc3Mgc2VydmljZSBrZXlzCiMgICAgaXRzIHBhc3N3b3JkLWd1ZXNzIGxpbWl0IG9uIHRoZSBmaXJzdCBYLUZvcndhcmRlZC1Gb3IgZW50cnksIHNvIFgtRm9yd2FyZGVkLUZvciBpcyByZXBsYWNlZCB3aXRoIHRoZQojICAgIGNsaWVudF9pcCBDYWRkeSByZWFkcyBmcm9tIFgtUmVhbC1JUCwgYW5kIFgtRm9yd2FyZGVkLUhvc3Qgd2l0aCB0aGUgSG9zdCBSYWlsd2F5IHJvdXRlZCBvbi4gQW55IG90aGVyCiMgICAgcGVlciAobG9jYWwgRG9ja2VyLCBSYWlsd2F5J3MgcHJpdmF0ZSBuZXR3b3JrKSBnZXRzIHVwc3RyZWFtJ3MgYmVoYXZpb3VyIHVuY2hhbmdlZC4KewoJYWRtaW4gb2ZmCglhdXRvX2h0dHBzIG9mZgoJc2VydmVycyB7CgkJdHJ1c3RlZF9wcm94aWVzIHN0YXRpYyAxMDAuNjQuMC4wLzEwCgkJY2xpZW50X2lwX2hlYWRlcnMgWC1SZWFsLUlQCgl9Cn0KCjo4MCB7Cglyb3V0ZSB7CgkJIyBUaGUgZGVjb2RlZCBidXQgdW5jbGVhbmVkIHBhdGg6IHBhdGhfcmVnZXhwIHdvdWxkIG1hdGNoIGFmdGVyIGRvdCBzZWdtZW50cyBhcmUgcmVtb3ZlZCwgYnkgd2hpY2gKCQkjIHBvaW50ICJoZWFsdGgjLy4uIiBpcyBhbHJlYWR5IGdvbmUuCgkJQGFtYmlndW91cyB2YXJzX3JlZ2V4cCB7aHR0cC5yZXF1ZXN0LnVyaS5wYXRofSBgWyU/I1x4MDAtXHgxZlx4NWNceDdmXXwgJGAKCQlyZXNwb25kIEBhbWJpZ3VvdXMgNDAwIHsKCQkJY2xvc2UKCQl9CgkJcmVxdWVzdF9oZWFkZXIgWC1Gb3J3YXJkZWQtRm9yIHtjbGllbnRfaXB9CgkJcmVxdWVzdF9oZWFkZXIgWC1Gb3J3YXJkZWQtSG9zdCB7aG9zdH0KCQlpbXBvcnQgcm91dGVzLmNhZGR5Cgl9Cn0K" | base64 -d >/app/caddy-railway/Caddyfile; export SURFSENSE_LOCAL_CADDYFILE=/app/caddy-railway/Caddyfile; if [ -z "${SURFSENSE_LOCAL_DOMAIN:-}" ] && [ -n "${RAILWAY_PUBLIC_DOMAIN:-}" ]; then export SURFSENSE_LOCAL_DOMAIN="$RAILWAY_PUBLIC_DOMAIN"; fi; [ "$(stat -c %u:%g /data)" = 1000:1000 ] || chown 1000:1000 /data; exec setpriv --reuid=1000 --regid=1000 --clear-groups tini -g -- node /app/surfsense_local/headless/main.ts'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/surfsense-research)
