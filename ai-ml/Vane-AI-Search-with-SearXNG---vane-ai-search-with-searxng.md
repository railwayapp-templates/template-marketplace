# Deploy Vane AI Search with SearXNG on Railway

Vane (formerly Perplexica) AI search with private SearXNG and login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vane-ai-search-with-searxng)

## About

Deploy Vane, the open-source AI answering engine formerly called Perplexica, with its own private SearXNG metasearch instance and a password-protected gateway. Ask a question and get an answer with numbered citations linking to the web sources it used.

[Vane](https://github.com/ItzCrazyKns/Vane) searches the web through [SearXNG](https://github.com/searxng/searxng), reads the results, and has the language model of your choice write a cited answer. This template runs Vane `v1.12.2` and SearXNG as separate private services, each pinned to an exact image digest, and puts a Caddy gateway with a generated password in front of them. Vane's settings, chat history and uploads are kept on a persistent volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vane Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| Vane | `itzcrazykns1337/vane:slim-v1.12.2@sha256:d2878cf9c91962aa3fc053b59bc9b89adcbdcaeb7ee36b54906e853464b2c190` | Database |
| SearXNG | `searxng/searxng:2026.11.15-2d500cb6b@sha256:932f69dca010db9880bddebb2171f05d8e1a25d04a59149ff65409993d680024` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Vane Gateway | 8080 | Public gateway listener. |
| `VANE_PASSWORD` | Vane Gateway | (secret) | Generated password required by the public Basic Auth gateway. |
| `VANE_UPSTREAM` | Vane Gateway | - | Private Vane endpoint behind the gateway. |
| `VANE_USERNAME` | Vane Gateway | (secret) | Username required by the public Basic Auth gateway. |
| `PORT` | Vane | 3000 | Vane web listener that Railway health-checks. |
| `HOSTNAME` | Vane | :: | Listen on all IPv4 and IPv6 addresses so the gateway can reach Vane privately. |
| `SEARXNG_API_URL` | Vane | - | Private SearXNG endpoint Vane queries for web results. |
| `PORT` | SearXNG | 8080 | Private SearXNG listener that Railway health-checks. |
| `SEARXNG_SECRET` | SearXNG | (secret) | Generated secret key for the private SearXNG instance. |

## Configuration

- **Start command:** `/bin/sh -ec '[ "${#VANE_PASSWORD}" -ge 16 ] || { echo "VANE_PASSWORD must have 16 or more characters; refusing to start" >&2; exit 64; }; [ -n "${VANE_USERNAME:-}" ] && [ -n "${VANE_UPSTREAM:-}" ] && [ -n "${PORT:-}" ] || { echo "VANE_USERNAME, VANE_UPSTREAM and PORT are required" >&2; exit 64; }; VANE_PASSWORD_HASH="$(printf "%s\n" "$VANE_PASSWORD" | caddy hash-password)"; export VANE_PASSWORD_HASH; unset VANE_PASSWORD; printf "%s\n" "{" "admin off" "auto_https off" "persist_config off" "servers {" "trusted_proxies static private_ranges 100.64.0.0/10" "}" "}" ":{\$PORT} {" "handle /healthz {" "respond \"ok\" 200" "}" "handle {" "basic_auth bcrypt Vane {" "{\$VANE_USERNAME} {\$VANE_PASSWORD_HASH}" "}" "reverse_proxy {\$VANE_UPSTREAM} {" "header_up -Authorization" "flush_interval -1" "}" "}" "}" >/tmp/Caddyfile; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/providers`
- **Volume:** `/home/vane/data`
- **Start command:** `/bin/sh -ec 'printf "%s\n" "use_default_settings: true" "general:" "  instance_name: Vane SearXNG" "search:" "  formats:" "    - html" "    - json" "server:" "  limiter: false" "  public_instance: false" "  image_proxy: false" "engines:" "  - name: brave" "    disabled: true" >/etc/searxng/settings.yml; exec /usr/local/searxng/entrypoint.sh'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/vane-ai-search-with-searxng)
