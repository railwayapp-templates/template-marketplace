# Deploy bolt.diy App Builder on Railway

bolt.diy AI app builder behind a login gateway; bring your own model key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/boltdiy-app-builder)

## About

Deploy bolt.diy, the open-source AI app builder from the Bolt.new team, behind a password-protected gateway. Describe an app in chat and bolt.diy writes the code, runs it in your browser, and lets you edit, preview and export it, using the model provider and API key you choose.

[bolt.diy](https://github.com/stackblitz-labs/bolt.diy) is a self-hosted alternative to Bolt.new that works with OpenAI, Anthropic, Google, OpenRouter, Groq, DeepSeek, Mistral, xAI and any OpenAI-compatible endpoint. This template runs bolt.diy `v1.0.3`, pinned to an exact image digest, as a private service, and puts a Caddy gateway with a generated password in front of it. Generated projects run in a WebContainer in your browser; chats and files are saved in your browser, so the server needs no database or volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bolt-diy | `ghcr.io/stackblitz-labs/bolt.diy:v1.0.3@sha256:89f1061e2ffad4f51125c6f931f18a4b2aaec2a1010799ea6b9608f399d7c99e` | Worker |
| bolt-diy Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | bolt-diy | 5173 | bolt.diy listener that Railway health-checks. |
| `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` | bolt-diy | - | Host names the preview server accepts: the private domain the gateway sends and Railway's health checker. |
| `PORT` | bolt-diy Gateway | 8080 | Public gateway listener. |
| `BOLT_PASSWORD` | bolt-diy Gateway | (secret) | Generated password for the public Basic Auth login (16 or more characters). |
| `BOLT_UPSTREAM` | bolt-diy Gateway | - | Private bolt.diy endpoint behind the gateway. |
| `BOLT_USERNAME` | bolt-diy Gateway | (secret) | Username for the public Basic Auth login (letters, digits, dot, dash, underscore). |

## Configuration

- **Start command:** `/bin/sh -ec 'mkdir -p /etc/ssl/certs; node -p "require(\"tls\").rootCertificates.join(\"\\n\")" >/etc/ssl/cert.pem; ln -sf /etc/ssl/cert.pem /etc/ssl/certs/ca-certificates.crt; exec pnpm run start'`
- **Healthcheck:** `/api/health`
- **Start command:** `/bin/sh -ec '[ "${#BOLT_PASSWORD}" -ge 16 ] || { echo "BOLT_PASSWORD must have 16 or more characters; refusing to start" >&2; exit 64; }; case "${BOLT_USERNAME:-}" in "" | *[!A-Za-z0-9._-]*) echo "BOLT_USERNAME must be letters, digits, dot, dash or underscore" >&2; exit 64;; esac; case "${BOLT_UPSTREAM:-}" in "" | *[!A-Za-z0-9.:-]*) echo "BOLT_UPSTREAM must be host:port" >&2; exit 64;; esac; case "${PORT:-}" in "" | *[!0-9]*) echo "PORT must be a number" >&2; exit 64;; esac; BOLT_PASSWORD_HASH="$(printf "%s\n" "$BOLT_PASSWORD" | caddy hash-password)"; export BOLT_PASSWORD_HASH; unset BOLT_PASSWORD; printf %s "ewoJYWRtaW4gb2ZmCglhdXRvX2h0dHBzIG9mZgoJcGVyc2lzdF9jb25maWcgb2ZmCglzZXJ2ZXJzIHsKCQkjIFJhaWx3YXkncyBlZGdlIGNvbm5lY3RzIGZyb20gMTAwLjY0LjAuMC8xMCBhbmQgcmVwbGFjZXMgdGhlIGNsaWVudCdzIGZvcndhcmRpbmcgaGVhZGVyczoKCQkjIFgtUmVhbC1JUCBpcyB0aGUgY2xpZW50LCBYLUZvcndhcmRlZC1Gb3IgaXMgIjxjbGllbnQ+LCA8ZWRnZSBwdWJsaWMgYWRkcmVzcz4iLiBUYWtlIHRoZQoJCSMgY2xpZW50IGZyb20gWC1SZWFsLUlQIG9ubHkgZnJvbSB0aGF0IHJhbmdlOyBhbnkgb3RoZXIgcGVlciBpcyBpdHMgb3duIGNsaWVudCBhZGRyZXNzLgoJCXRydXN0ZWRfcHJveGllcyBzdGF0aWMgMTAwLjY0LjAuMC8xMAoJCWNsaWVudF9pcF9oZWFkZXJzIFgtUmVhbC1JUAoJfQp9CgojIGJvbHQuZGl5IHJ1bnMgdW5kZXIgVml0ZSdzIENsb3VkZmxhcmUgcHJldmlldyBydW50aW1lOiBpdHMgcmF0ZSBsaW1pdGVyIGtleXMgb24gQ0YtQ29ubmVjdGluZy1JUCwKIyB3aGljaCBtaW5pZmxhcmUgZmlsbHMgaW4gb25seSB3aGVuIHRoZSByZXF1ZXN0IGxhY2tzIGl0LiBPdmVyd3JpdGUgZXZlcnkgY2xpZW50LWFkZHJlc3MgaGVhZGVyIHdpdGgKIyB0aGUgb25lIGFkZHJlc3MgcmVzb2x2ZWQgYWJvdmUsIHNvIGEgY2xpZW50IGNhbm5vdCBwaWNrIGl0cyBvd24gYnVja2V0IGFuZCB1c2VycyBkbyBub3Qgc2hhcmUgb25lLgooY2xpZW50X2FkZHJlc3MpIHsKCWhlYWRlcl91cCBDRi1Db25uZWN0aW5nLUlQIHtjbGllbnRfaXB9CgloZWFkZXJfdXAgWC1SZWFsLUlQIHtjbGllbnRfaXB9CgloZWFkZXJfdXAgWC1Gb3J3YXJkZWQtRm9yIHtjbGllbnRfaXB9CgloZWFkZXJfdXAgLUZvcndhcmRlZAoJaGVhZGVyX3VwIC1UcnVlLUNsaWVudC1JUAp9Cgo6eyRQT1JUfSB7CgkjIEFub255bW91cyBoZWFsdGggY2hlY2ssIGFuc3dlcmVkIGJ5IGJvbHQuZGl5IGl0c2VsZiBzbyBhIGhlYWx0aHkgZ2F0ZXdheSBtZWFucyBhIHJlYWNoYWJsZSBhcHAuCglAaGVhbHRoIHsKCQlwYXRoIC9oZWFsdGh6CgkJbWV0aG9kIEdFVCBIRUFECgl9CgloYW5kbGUgQGhlYWx0aCB7CgkJcmVxdWVzdF9oZWFkZXIgLUF1dGhvcml6YXRpb24KCQlyZXdyaXRlICogL2FwaS9oZWFsdGgKCQlyZXZlcnNlX3Byb3h5IHskQk9MVF9VUFNUUkVBTX0gewoJCQloZWFkZXJfdXAgSG9zdCB7dXBzdHJlYW1faG9zdHBvcnR9CgkJCWltcG9ydCBjbGllbnRfYWRkcmVzcwoJCX0KCX0KCgkjIEV2ZXJ5dGhpbmcgZWxzZSBuZWVkcyB0aGUgZ2F0ZXdheSBsb2dpbi4gYm9sdC5kaXkgaGFzIG5vIGFjY291bnRzLCBrZWVwcyBwcm92aWRlciBrZXlzIGluCgkjIGNvb2tpZXMsIGFuZCBwcm94aWVzIGdpdCByZXF1ZXN0cyAod2l0aCBhbnkgQXV0aG9yaXphdGlvbiBoZWFkZXIpIHRvIGFyYml0cmFyeSBob3N0cywgc28gdGhlCgkjIGdhdGV3YXkgY3JlZGVudGlhbCBpcyByZW1vdmVkIGJlZm9yZSB0aGUgcmVxdWVzdCByZWFjaGVzIGl0LiBib2x0LmRpeSdzIHByZXZpZXcgc2VydmVyIG9ubHkKCSMgYWNjZXB0cyBpdHMgb3duIHByaXZhdGUgaG9zdCBuYW1lIChfX1ZJVEVfQURESVRJT05BTF9TRVJWRVJfQUxMT1dFRF9IT1NUUyksIHNvIEhvc3QgaXMKCSMgcmV3cml0dGVuIHRvIHRoZSB1cHN0cmVhbTsgdGhlIHB1YmxpYyBob3N0IHN0YXlzIGluIFgtRm9yd2FyZGVkLUhvc3QuIGZsdXNoX2ludGVydmFsIC0xIGtlZXBzCgkjIHN0cmVhbWVkIG1vZGVsIG91dHB1dCB1bmJ1ZmZlcmVkLgoJaGFuZGxlIHsKCQliYXNpY19hdXRoIGJjcnlwdCBib2x0LmRpeSB7CgkJCXskQk9MVF9VU0VSTkFNRX0geyRCT0xUX1BBU1NXT1JEX0hBU0h9CgkJfQoJCXJldmVyc2VfcHJveHkgeyRCT0xUX1VQU1RSRUFNfSB7CgkJCWhlYWRlcl91cCAtQXV0aG9yaXphdGlvbgoJCQloZWFkZXJfdXAgSG9zdCB7dXBzdHJlYW1faG9zdHBvcnR9CgkJCWltcG9ydCBjbGllbnRfYWRkcmVzcwoJCQlmbHVzaF9pbnRlcnZhbCAtMQoJCX0KCX0KfQo=" | base64 -d >/tmp/Caddyfile; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/boltdiy-app-builder)
