# Deploy SEVO Panel on Railway

management panel for WebSocket and TLS,Telegram MTProto proxy and warp-ip.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-panel)

## About

SE7O-SNA Panel v3 is a self-hosted subscription management panel for VLESS over WebSocket and TLS, bundled with an integrated Telegram MTProto proxy and Aether tunnel exit support. Built with FastAPI, it ships the backend, REST API, and web dashboard together (entry point `main.py`, application code under `app/`), with SQLite or PostgreSQL storage. It handles inbound lifecycle with custom outbound routing, per-user quotas, live traffic analytics, secure secret paths, and Telegram alerts — and runs an `mtg` proxy in the same container so Telegram stays reachable alongside your VLESS links.

Hosting SE7O-SNA Panel means running one Python process that terminates WebSocket connections, serves an authenticated dashboard under a secret path (`/secret_path/panel`), and supervises the bundled `mtg` proxy. The container listens on the HTTP port Railway injects, so no reverse proxy or build pipeline is needed. The MTProto proxy runs on a separate internal port (443) and is exposed through a Railway TCP Proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SE7O-SNA-panel | [soroushse7o/SEVO-panel](https://github.com/soroushse7o/SEVO-panel) (root: /) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Listening port. Railway injects its own value. |
| `DOMAIN` | - | Public domain of the service, e.g. example.up.railway.app |
| `DB_PATH` | /data/panel.db | SQLite file. Mount a persistent Volume at /data, or all data is lost on redeploy. |
| `AETHER_DIR` | /data/aether | Aether working dir (keeps the downloaded binary/state on the Volume). |
| `SECRET_KEY` | (secret) | Signs JWT session cookies. If unset, a new key is generated on every restart and all sessions are invalidated. |
| `SECRET_PATH` | (secret) | Secret admin URL prefix. Panel is reachable only at https://<domain>/<SECRET_PATH>/panel (3-64 chars: letters, digits, - _). |
| `MTPROXY_PORT` | 443 | Port the proxy listens on inside the container. |
| `ADMIN_PASSWORD` | (secret) | CHANGE THIS. Min 8 chars with upper case, lower case and a digit. |
| `ADMIN_USERNAME` | (secret) | Panel login username. Defaults to admin. |
| `MTPROXY_SECRET` | (secret) | Optional fixed proxy secret. Empty = auto-generated. |
| `AETHER_OUTBOUND` | - | direct | auto | aether (fail-closed). Empty = use the mode saved in the panel. When set, it overrides the panel setting. |
| `MTPROXY_ENABLED` | false | Set to true to run the Telegram proxy next to the panel. |
| `AETHER_AUTO_START` | 1 | Start the tunnel automatically after every restart (1/0). Overrides the panel checkbox when set. |
| `WATCHDOG_TICK_SEC` | 5 | How often the watchdog loop wakes up. |
| `WATCHDOG_STUCK_SEC` | 300 | Restart if the tunnel is stuck in a non-connected phase this long. |
| `MTPROXY_CONCURRENCY` | 4096 | Max concurrent proxy connections. |
| `MTPROXY_FAKE_DOMAIN` | www.cloudflare.com | Fake-TLS domain used by the proxy. |
| `MTPROXY_PUBLIC_HOST` | - | Public host shown in the proxy link. Empty = auto (Railway TCP proxy domain if available). |
| `MTPROXY_PUBLIC_PORT` | - | Public port shown in the proxy link. Empty = auto (Railway TCP proxy port if available). |
| `WATCHDOG_STABLE_SEC` | 60 | Time connected before a run counts as stable (and is saved as last known-good). |
| `WATCHDOG_INTERVAL_SEC` | 30 | Seconds between health probes. |
| `WATCHDOG_MAX_FAILURES` | 3 | Failed probes in a row before a restart. |
| `WATCHDOG_FALLBACK_AFTER` | 3 | Failed starts before falling back to the last known-good preset. |
| `WATCHDOG_BACKOFF_MAX_SEC` | 300 | Upper limit for the restart delay. |
| `SWEEP_CONNECT_TIMEOUT_SEC` | 60 | Max wait for each combination to connect (multiplied by 1x-3x depending on scan mode). |
| `WATCHDOG_BACKOFF_BASE_SEC` | 2 | First restart delay; doubles on each failure. |
| `WATCHDOG_PROBE_TIMEOUT_SEC` | 10 | Timeout of a single probe. |

## Configuration

- **Start command:** `python main.py`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/`

**Category:** Other · **Languages:** Python, Dockerfile, Procfile

[View on Railway →](https://railway.com/deploy/self-hosted-panel)
