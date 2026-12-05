# Deploy NATS on Railway

NATS messaging server with JetStream streams, key-value and WebSockets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nats-io)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/nats-io?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nats)

[NATS](https://github.com/nats-io/nats-server) is a fast, lightweight messaging system for connecting services, devices and AI agents. It handles publish/subscribe, request/reply and queue groups with sub-millisecond latency, and its built-in JetStream engine adds persistent streams with replay and acknowledgements, a key-value store and an object store. Clients exist for Go, JavaScript and TypeScript, Python, Rust, Java, .NET, C and more. This template runs the official NATS server 2.15.3 on Railway with JetStream on a persistent volume, token authentication, a private-network address, a TCP proxy, and WebSockets on the HTTPS domain.

Deploy and wait for the green check. The service's Variables tab then holds three ready-made connection URLs, each with the generated `NATS_TOKEN` inside:

- **`NATS_URL`**, for other services in the same Railway project: `nats://TOKEN@nats.railway.internal:4222`. Reference it from another service as `${{nats.NATS_URL}}`. This traffic never leaves Railway's private network.
- **`NATS_WSS_URL`**, for clients outside Railway: `wss://your-app.up.railway.app`, encrypted by Railway's HTTPS edge. The Go, JavaScript, Python and Rust clients and the `nats` CLI accept `wss://` URLs; pass the token as the client's token option.
- **`NATS_PUBLIC_URL`**, the TCP proxy (`nats://TOKEN@xxx.proxy.rlwy.net:PORT`), for clients that only speak plain NATS. It isn't encrypted, so prefer the WebSocket URL across the internet.

Try it with the [`nats` CLI](https://github.com/nats-io/natscli):

```
nats -s "$NATS_WSS_URL" --token "$NATS_TOKEN" pub hello world
nats -s "$NATS_WSS_URL" --token "$NATS_TOKEN" stream add ORDERS --subjects "orders.>" --defaults
```

**Your data lives on the volume at `/data`:** JetStream streams, key-value buckets and object stores are in `/data/jetstream`. Redeploys, restarts and upgrades keep them. Plain publish/subscribe messages are never stored, by design.

**Rotating the token:** change `NATS_TOKEN` and redeploy. The connection URLs follow it, and services referencing `${{nats.NATS_URL}}` pick up the new one on their next deploy.

**Optional settings**, set as variables:
- `NATS_JETSTREAM_MAX_MEMORY`: the limit for in-memory streams (for example `256M`). By default a quarter of the service's memory limit.
- `NATS_JETSTREAM_MAX_FILE`: the limit for file streams on the volume (for example `10G`). By default NATS uses the volume's free space.

**Your own config:** for users and permissions, accounts, leaf nodes or TLS, put a NATS config file at `/data/nats.conf`. It then replaces this template's generated config entirely; keep `http: "[::]:8222"` in it for the healthcheck.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nats | [two-workspaces/nats](https://github.com/two-workspaces/nats) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8222 | Monitoring port, used by the healthcheck. Do not change. |
| `NATS_URL` | - | Connection URL for other services in this project (reference it as ${{nats.NATS_URL}}). |
| `NATS_TOKEN` | (secret) | Token every client connects with, generated for you. Change it here and redeploy to rotate it. |
| `NATS_WSS_URL` | - | Encrypted WebSocket URL from outside Railway, through the HTTPS domain. |
| `NATS_PUBLIC_URL` | - | Connection URL from outside Railway over the TCP proxy (unencrypted; prefer NATS_WSS_URL). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 4222
- **Volume:** `/data`

**Category:** Queues · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/nats-io)
