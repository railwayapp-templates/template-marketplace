# Deploy OpenLIT OTLP Observability Stack on Railway

OpenLIT LLM observability with ClickHouse, key-gated OTLP, signup closed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openlit-otlp-observability-stack)

## About

[OpenLIT](https://github.com/openlit/openlit) is the open source, OpenTelemetry-native observability platform for LLM apps and AI agents. Send traces, metrics and logs from any OpenTelemetry SDK or the OpenLIT SDKs, then explore requests, token usage, cost, latency, exceptions and GPU metrics. OpenLIT also ships a prompt hub, a secrets vault, an LLM playground (Openground), evaluations and realtime rules.

This template is secure by default: the upstream default login (`user@openlit.io` / `openlituser`) is replaced by a generated password, self sign-up is blocked at the gateway (OpenLIT has no setting for that), and OTLP writes require an OpenLIT API key. It boots without any LLM provider key.

First steps after deploy:

1. Open the OpenLIT Gateway URL and log in as `user@openlit.io` with the `OPENLIT_ADMIN_PASSWORD` variable of the OpenLIT service.
2. Create an API key in Settings, API Keys.
3. Point your app at the gateway: `OTEL_EXPORTER_OTLP_ENDPOINT=https://` and `OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer `, or `openlit.init(otlp_endpoint=..., otlp_headers=...)`.
4. Apps in the same Railway project can send to `http://openlit.railway.internal:4318` instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `clickhouse/clickhouse-server:26.3.62.3` | Database |
| OpenLIT | `ghcr.io/openlit/openlit:2.1.1` | Database |
| OpenLIT Gateway | `caddy:2.11-alpine` | Web service |
| NATS | `nats:2.14.9-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClickHouse | 8123 | ClickHouse HTTP port, used by Railway's healthcheck (/ping). |
| `CLICKHOUSE_DB` | ClickHouse | openlit | Database created on first boot by the image entrypoint. |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user OpenLIT connects as. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Generated ClickHouse password (upstream compose ships OPENLIT). |
| `PORT` | OpenLIT | 3000 | UI listen port. Railway's healthcheck probes $PORT; keep it equal to DOCKER_PORT. |
| `HOSTNAME` | OpenLIT | :: | UI bind address. :: is dual stack in Node, so the gateway reaches it over Railway's IPv6 private network. |
| `NATS_URL` | OpenLIT | - | NATS JetStream for realtime rule findings (private network). |
| `DOCKER_PORT` | OpenLIT | 3000 | The upstream entrypoint binds the Next.js UI to DOCKER_PORT (it overwrites PORT with it). |
| `INIT_DB_HOST` | OpenLIT | - | ClickHouse host for the default database config (private network). |
| `INIT_DB_PORT` | OpenLIT | 8123 | ClickHouse HTTP port. |
| `NEXTAUTH_URL` | OpenLIT | - | Public URL of the OpenLIT gateway. Update it if you add a custom domain (OAuth redirect URIs depend on it). |
| `GITHUB_CLIENT_ID` | OpenLIT | - | Optional GitHub OAuth login. Any GitHub user can then create an account, so prefer an org-restricted provider (Okta, Entra ID). |
| `GOOGLE_CLIENT_ID` | OpenLIT | - | Optional Google OAuth login. Any Google account can then create an account. |
| `INIT_DB_DATABASE` | OpenLIT | - | ClickHouse database for traces, metrics and logs. |
| `INIT_DB_PASSWORD` | OpenLIT | (secret) | ClickHouse password. Stored in SQLite on first boot only; if you rotate it later, also edit the database config in Settings. |
| `INIT_DB_USERNAME` | OpenLIT | (secret) | ClickHouse user. |
| `NATS_ENGINE_USER` | OpenLIT | (secret) | NATS user for the realtime engine (fixed in the NATS config). |
| `TELEMETRY_ENABLED` | OpenLIT | false | Anonymous product telemetry to the OpenLIT team. Upstream compose sets true; set true to opt in. |
| `NATS_RECEIVER_USER` | OpenLIT | (secret) | NATS user for the OTLP receiver (fixed in the NATS config). |
| `SQLITE_DATABASE_URL` | OpenLIT | file:/app/client/data/data.db | Users, orgs, API keys and settings live in SQLite on this service's volume. |
| `GITHUB_CLIENT_SECRET` | OpenLIT | (secret) | Optional GitHub OAuth secret. |
| `GOOGLE_CLIENT_SECRET` | OpenLIT | (secret) | Optional Google OAuth secret. |
| `NATS_ENGINE_PASSWORD` | OpenLIT | (secret) | NATS engine password, referenced from the NATS service. |
| `OTLP_AUTH_FAIL_BURST` | OpenLIT | 200 | Rejected API keys allowed per client IP before 429. Raised from 20 because every request arrives from the gateway's IP. |
| `OTLP_REQUIRE_API_KEY` | OpenLIT | (secret) | Reject OTLP writes without an OpenLIT API key (Authorization: Bearer <key>). Keep true: the OTLP endpoint is public through the gateway. |
| `NATS_RECEIVER_PASSWORD` | OpenLIT | (secret) | NATS receiver password, referenced from the NATS service. |
| `OPENLIT_ADMIN_PASSWORD` | OpenLIT | (secret) | Password for the admin login user@openlit.io. Applied on every boot by the template's start wrapper, replacing the public upstream default. Change it here (not in the UI), then redeploy. |
| `OTLP_AUTH_FAIL_PER_MIN` | OpenLIT | 600 | Refill rate for OTLP_AUTH_FAIL_BURST. |
| `PORT` | OpenLIT Gateway | 8080 | Gateway listen port (public domain target). |
| `UPSTREAM_UI` | OpenLIT Gateway | - | Private address of the OpenLIT UI. |
| `ALLOW_SIGNUP` | OpenLIT Gateway | false | OpenLIT has no setting to disable email sign-up, so the gateway blocks it. Set true only while teammates register, then back to false. |
| `UPSTREAM_OTLP` | OpenLIT Gateway | - | Private address of the OpenLIT OTLP/HTTP receiver, served publicly on /v1/traces, /v1/metrics and /v1/logs. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | OpenLIT Gateway | true | Alpine image: enables resolution of *.railway.internal. |
| `NATS_ENGINE_PASSWORD` | NATS | (secret) | Password for the openlit-engine NATS user (consumes realtime signals). |
| `NATS_RECEIVER_PASSWORD` | NATS | (secret) | Password for the openlit-receiver NATS user (publishes realtime signals). |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | NATS | true | Alpine image: enables Railway private networking. |

## Configuration

- **Start command:** `bash -c 'mkdir -p /etc/clickhouse-server/config.d && echo PGNsaWNraG91c2U+CiAgICA8bGlzdGVuX2hvc3Q+Ojo8L2xpc3Rlbl9ob3N0PgogICAgPGxpc3Rlbl90cnk+MTwvbGlzdGVuX3RyeT4KICAgIDxsb2dnZXI+CiAgICAgICAgPGxldmVsPndhcm5pbmc8L2xldmVsPgogICAgICAgIDxjb25zb2xlPnRydWU8L2NvbnNvbGU+CiAgICA8L2xvZ2dlcj4KICAgIDxxdWVyeV9sb2c+CiAgICAgICAgPHR0bD5ldmVudF9kYXRlICsgSU5URVJWQUwgMyBEQVkgREVMRVRFPC90dGw+CiAgICAgICAgPGZsdXNoX2ludGVydmFsX21pbGxpc2Vjb25kcz42MDAwMDwvZmx1c2hfaW50ZXJ2YWxfbWlsbGlzZWNvbmRzPgogICAgPC9xdWVyeV9sb2c+CiAgICA8dHJhY2VfbG9nIHJlbW92ZT0iMSIvPgogICAgPHRleHRfbG9nIHJlbW92ZT0iMSIvPgogICAgPG1ldHJpY19sb2cgcmVtb3ZlPSIxIi8+CiAgICA8YXN5bmNocm9ub3VzX21ldHJpY19sb2cgcmVtb3ZlPSIxIi8+CiAgICA8bGF0ZW5jeV9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8cXVlcnlfbWV0cmljX2xvZyByZW1vdmU9IjEiLz4KICAgIDxwcm9jZXNzb3JzX3Byb2ZpbGVfbG9nIHJlbW92ZT0iMSIvPgogICAgPHBhcnRfbG9nIHJlbW92ZT0iMSIvPgogICAgPGVycm9yX2xvZyByZW1vdmU9IjEiLz4KPC9jbGlja2hvdXNlPgo= | base64 -d > /etc/clickhouse-server/config.d/openlit.xml && exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `bash -c 'echo IyEvYmluL2Jhc2gKc2V0IC1ldW8gcGlwZWZhaWwKOiAiJHtPUEVOTElUX0FETUlOX1BBU1NXT1JEOj9PUEVOTElUX0FETUlOX1BBU1NXT1JEIGlzIHJlcXVpcmVkfSIKaWYgWyAiJHsjT1BFTkxJVF9BRE1JTl9QQVNTV09SRH0iIC1sdCAxMiBdIHx8IFsgIiRPUEVOTElUX0FETUlOX1BBU1NXT1JEIiA9ICJvcGVubGl0dXNlciIgXTsgdGhlbgogIGVjaG8gIltvcGVubGl0LXJhaWx3YXldIE9QRU5MSVRfQURNSU5fUEFTU1dPUkQgbXVzdCBiZSBhdCBsZWFzdCAxMiBjaGFyYWN0ZXJzIGFuZCBub3QgdGhlIHVwc3RyZWFtIGRlZmF1bHQiID4mMgogIGV4aXQgMQpmaQpjZCAvYXBwL2NsaWVudApleHBvcnQgUEFUSD0iL2FwcC9jbGllbnQvbm9kZV9tb2R1bGVzLy5iaW46JFBBVEgiCmV4cG9ydCBTUUxJVEVfREFUQUJBU0VfVVJMPSIke1NRTElURV9EQVRBQkFTRV9VUkw6LWZpbGU6L2FwcC9jbGllbnQvZGF0YS9kYXRhLmRifSIKbWtkaXIgLXAgL2FwcC9jbGllbnQvZGF0YQpjaG1vZCA3MDAgL2FwcC9jbGllbnQvZGF0YQpwcmlzbWEgbWlncmF0ZSBkZXBsb3kKY2F0ID4gL3RtcC9vcGVubGl0LWFkbWluLmpzIDw8J0pTJwpjb25zdCBmcyA9IHJlcXVpcmUoImZzIik7CmNvbnN0IHpsaWIgPSByZXF1aXJlKCJ6bGliIik7CmNvbnN0IGNyeXB0byA9IHJlcXVpcmUoImNyeXB0byIpOwpjb25zdCB7IFByaXNtYUNsaWVudCB9ID0gcmVxdWlyZSgiL2FwcC9jbGllbnQvbm9kZV9tb2R1bGVzL0BwcmlzbWEvY2xpZW50Iik7CmNvbnN0IERJUiA9ICIvYXBwL2NsaWVudC9kYXRhLy5ib290c3RyYXAiOwpjb25zdCBMSUIgPSBESVIgKyAiL2JjcnlwdGpzLTIuNC4zLmpzIjsKY29uc3QgVEdaID0gImh0dHBzOi8vcmVnaXN0cnkubnBtanMub3JnL2JjcnlwdGpzLy0vYmNyeXB0anMtMi40LjMudGd6IjsKY29uc3QgU0hBNTEyID0gIlYvSHkvWDlWdDdmM0JiUEpFaThCZFZGTUJ5SGkrak5YcllrVzNodWF5YlYva1EwS0pnMFk2UGtFTWJuK3plVCtpK1NpS1ovSE1xSkdJSXQ0TFpEcU5RPT0iOwpjb25zdCBFTUFJTCA9ICJ1c2VyQG9wZW5saXQuaW8iOwoKYXN5bmMgZnVuY3Rpb24gbG9hZEJjcnlwdCgpIHsKICBpZiAoIWZzLmV4aXN0c1N5bmMoTElCKSkgewogICAgbGV0IHRnejsKICAgIGZvciAobGV0IGkgPSAxOyBpIDw9IDUgJiYgIXRnejsgaSsrKSB7CiAgICAgIHRyeSB7CiAgICAgICAgY29uc3QgcmVzID0gYXdhaXQgZmV0Y2goVEdaKTsKICAgICAgICBpZiAoIXJlcy5vaykgdGhyb3cgbmV3IEVycm9yKCJIVFRQICIgKyByZXMuc3RhdHVzKTsKICAgICAgICB0Z3ogPSBCdWZmZXIuZnJvbShhd2FpdCByZXMuYXJyYXlCdWZmZXIoKSk7CiAgICAgIH0gY2F0Y2ggKGUpIHsKICAgICAgICBjb25zb2xlLmVycm9yKCJbb3BlbmxpdC1yYWlsd2F5XSBiY3J5cHRqcyBkb3dubG9hZCBhdHRlbXB0ICIgKyBpICsgIiBmYWlsZWQ6ICIgKyBlLm1lc3NhZ2UpOwogICAgICAgIGF3YWl0IG5ldyBQcm9taXNlKChyKSA9PiBzZXRUaW1lb3V0KHIsIDMwMDApKTsKICAgICAgfQogICAgfQogICAgaWYgKCF0Z3opIHRocm93IG5ldyBFcnJvcigiY291bGQgbm90IGRvd25sb2FkIGJjcnlwdGpzIik7CiAgICBpZiAoY3J5cHRvLmNyZWF0ZUhhc2goInNoYTUxMiIpLnVwZGF0ZSh0Z3opLmRpZ2VzdCgiYmFzZTY0IikgIT09IFNIQTUxMikgdGhyb3cgbmV3IEVycm9yKCJiY3J5cHRqcyBpbnRlZ3JpdHkgbWlzbWF0Y2giKTsKICAgIGNvbnN0IHRhciA9IHpsaWIuZ3VuemlwU3luYyh0Z3opOwogICAgbGV0IG9mZiA9IDA7CiAgICBsZXQgc3JjID0gbnVsbDsKICAgIHdoaWxlIChvZmYgKyA1MTIgPD0gdGFyLmxlbmd0aCkgewogICAgICBjb25zdCBuYW1lID0gdGFyLnRvU3RyaW5nKCJ1dGY4Iiwgb2ZmLCBvZmYgKyAxMDApLnNwbGl0KCJcMCIpWzBdOwogICAgICBpZiAoIW5hbWUpIGJyZWFrOwogICAgICBjb25zdCBzaXplID0gcGFyc2VJbnQodGFyLnRvU3RyaW5nKCJ1dGY4Iiwgb2ZmICsgMTI0LCBvZmYgKyAxMzYpLnNwbGl0KCJcMCIpWzBdLnRyaW0oKSB8fCAiMCIsIDgpOwogICAgICBpZiAobmFtZSA9PT0gInBhY2thZ2UvZGlzdC9iY3J5cHQuanMiKSB7IHNyYyA9IHRhci5zdWJhcnJheShvZmYgKyA1MTIsIG9mZiArIDUxMiArIHNpemUpOyBicmVhazsgfQogICAgICBvZmYgKz0gNTEyICsgTWF0aC5jZWlsKHNpemUgLyA1MTIpICogNTEyOwogICAgfQogICAgaWYgKCFzcmMpIHRocm93IG5ldyBFcnJvcigicGFja2FnZS9kaXN0L2JjcnlwdC5qcyBub3QgZm91bmQgaW4gYmNyeXB0anMgdGFyYmFsbCIpOwogICAgZnMubWtkaXJTeW5jKERJUiwgeyByZWN1cnNpdmU6IHRydWUsIG1vZGU6IDBvNzAwIH0pOwogICAgZnMud3JpdGVGaWxlU3luYyhMSUIsIHNyYywgeyBtb2RlOiAwbzYwMCB9KTsKICB9CiAgcmV0dXJuIHJlcXVpcmUoTElCKTsKfQoKKGFzeW5jICgpID0+IHsKICBjb25zdCBiY3J5cHQgPSBhd2FpdCBsb2FkQmNyeXB0KCk7CiAgY29uc3QgcHcgPSBwcm9jZXNzLmVudi5PUEVOTElUX0FETUlOX1BBU1NXT1JEOwogIGNvbnN0IHByaXNtYSA9IG5ldyBQcmlzbWFDbGllbnQoKTsKICB0cnkgewogICAgY29uc3QgdXNlciA9IGF3YWl0IHByaXNtYS51c2VyLmZpbmRVbmlxdWUoeyB3aGVyZTogeyBlbWFpbDogRU1BSUwgfSwgc2VsZWN0OiB7IHBhc3N3b3JkOiB0cnVlIH0gfSk7CiAgICBpZiAodXNlciAmJiB1c2VyLnBhc3N3b3JkICYmIGJjcnlwdC5jb21wYXJlU3luYyhwdywgdXNlci5wYXNzd29yZCkpIHsKICAgICAgY29uc29sZS5sb2coIltvcGVubGl0LXJhaWx3YXldIGFkbWluICIgKyBFTUFJTCArICIgYWxyZWFkeSB1c2VzIE9QRU5MSVRfQURNSU5fUEFTU1dPUkQiKTsKICAgICAgcmV0dXJuOwogICAgfQogICAgY29uc3QgaGFzaCA9IGJjcnlwdC5oYXNoU3luYyhwdywgMTApOwogICAgYXdhaXQgcHJpc21hLnVzZXIudXBzZXJ0KHsKICAgICAgd2hlcmU6IHsgZW1haWw6IEVNQUlMIH0sCiAgICAgIHVwZGF0ZTogeyBwYXNzd29yZDogaGFzaCB9LAogICAgICBjcmVhdGU6IHsgZW1haWw6IEVNQUlMLCBwYXNzd29yZDogaGFzaCwgbmFtZTogIlVzZXIiLCBoYXNDb21wbGV0ZWRPbmJvYXJkaW5nOiB0cnVlIH0sCiAgICB9KTsKICAgIGNvbnNvbGUubG9nKCJbb3BlbmxpdC1yYWlsd2F5XSBhZG1pbiAiICsgRU1BSUwgKyAodXNlciA/ICIgcGFzc3dvcmQgcmVzZXQiIDogIiBjcmVhdGVkIikgKyAiIGZyb20gT1BFTkxJVF9BRE1JTl9QQVNTV09SRCIpOwogIH0gZmluYWxseSB7CiAgICBhd2FpdCBwcmlzbWEuJGRpc2Nvbm5lY3QoKTsKICB9Cn0pKCkuY2F0Y2goKGUpID0+IHsKICBjb25zb2xlLmVycm9yKCJbb3BlbmxpdC1yYWlsd2F5XSBhZG1pbiBib290c3RyYXAgZmFpbGVkOiAiICsgZS5tZXNzYWdlKTsKICBwcm9jZXNzLmV4aXQoMSk7Cn0pOwpKUwpub2RlIC90bXAvb3BlbmxpdC1hZG1pbi5qcwpleGVjIC9hcHAvY2xpZW50L3NjcmlwdHMvZW50cnlwb2ludC5zaAo= | base64 -d > /tmp/openlit-start.sh && exec bash /tmp/openlit-start.sh'`
- **Healthcheck:** `/login`
- **Volume:** `/app/client/data`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCnNldCAtZQo6ICIke1BPUlQ6P1BPUlQgaXMgcmVxdWlyZWR9Igo6ICIke1VQU1RSRUFNX1VJOj9VUFNUUkVBTV9VSSBpcyByZXF1aXJlZH0iCjogIiR7VVBTVFJFQU1fT1RMUDo/VVBTVFJFQU1fT1RMUCBpcyByZXF1aXJlZH0iClNJR05VUF9CTE9DSz0nICBAc2lnbnVwIHBhdGhfcmVnZXhwIHNpZ251cCAoP2kpcmVnaXN0ZXIKICBoYW5kbGUgQHNpZ251cCB7CiAgICByZXNwb25kICJTaWduLXVwIGlzIGRpc2FibGVkIG9uIHRoaXMgT3BlbkxJVCBpbnN0YW5jZS4gU2V0IEFMTE9XX1NJR05VUD10cnVlIG9uIHRoZSBnYXRld2F5IHRvIGFsbG93IGl0LiIgNDAzCiAgfScKaWYgWyAiJHtBTExPV19TSUdOVVA6LWZhbHNlfSIgPSAidHJ1ZSIgXTsgdGhlbiBTSUdOVVBfQkxPQ0s9JyAgIyBBTExPV19TSUdOVVA9dHJ1ZTogc2VsZiByZWdpc3RyYXRpb24gaXMgb3Blbic7IGZpCmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8RU9GCnsKICBhdXRvX2h0dHBzIG9mZgogIGFkbWluIG9mZgogIHNlcnZlcnMgewogICAgcHJvdG9jb2xzIGgxIGgyYwogIH0KfQo6JHtQT1JUfSB7CiAgaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7CiAgICByZXNwb25kICJvayIgMjAwCiAgfQoke1NJR05VUF9CTE9DS30KICBAb3RscCBwYXRoIC92MS90cmFjZXMgL3YxL21ldHJpY3MgL3YxL2xvZ3MKICBoYW5kbGUgQG90bHAgewogICAgcmVxdWVzdF9ib2R5IHsKICAgICAgbWF4X3NpemUgMzJNQgogICAgfQogICAgcmV2ZXJzZV9wcm94eSAke1VQU1RSRUFNX09UTFB9CiAgfQogIGhhbmRsZSB7CiAgICByZXZlcnNlX3Byb3h5ICR7VVBTVFJFQU1fVUl9IHsKICAgICAgaGVhZGVyX3VwIFgtRm9yd2FyZGVkLVByb3RvIGh0dHBzCiAgICB9CiAgfQp9CkVPRgpleGVjIGNhZGR5IHJ1biAtLWNvbmZpZyAvZXRjL2NhZGR5L0NhZGR5ZmlsZSAtLWFkYXB0ZXIgY2FkZHlmaWxlCg== | base64 -d > /tmp/gateway-start.sh && exec sh /tmp/gateway-start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'mkdir -p /etc/nats && echo aG9zdDogIjo6Igpwb3J0OiA0MjIyCmh0dHA6IDEyNy4wLjAuMTo4MjIyCm1heF9wYXlsb2FkOiAxTUIKCmpldHN0cmVhbSB7CiAgc3RvcmVfZGlyOiAiL2RhdGEiCiAgbWF4X2ZpbGVfc3RvcmU6IDFHQgogIG1heF9tZW1vcnlfc3RvcmU6IDY0TUIKfQoKYXV0aG9yaXphdGlvbiB7CiAgdXNlcnM6IFsKICAgIHsKICAgICAgdXNlcjogb3BlbmxpdC1yZWNlaXZlcgogICAgICBwYXNzd29yZDogJE5BVFNfUkVDRUlWRVJfUEFTU1dPUkQKICAgICAgcGVybWlzc2lvbnM6IHsKICAgICAgICBwdWJsaXNoOiB7CiAgICAgICAgICBhbGxvdzogWwogICAgICAgICAgICAib3BlbmxpdC5zaWduYWwuPiIsCiAgICAgICAgICAgICIkSlMuQVBJLlNUUkVBTS5DUkVBVEUuT1BFTkxJVF9TSUdOQUxTIiwKICAgICAgICAgICAgIiRKUy5BUEkuU1RSRUFNLlVQREFURS5PUEVOTElUX1NJR05BTFMiLAogICAgICAgICAgICAiJEpTLkFQSS5TVFJFQU0uSU5GTy5PUEVOTElUX1NJR05BTFMiCiAgICAgICAgICBdCiAgICAgICAgfQogICAgICAgIHN1YnNjcmliZTogeyBhbGxvdzogWyJfSU5CT1hfUkVDRUlWRVIuPiJdIH0KICAgICAgfQogICAgfSwKICAgIHsKICAgICAgdXNlcjogb3BlbmxpdC1lbmdpbmUKICAgICAgcGFzc3dvcmQ6ICROQVRTX0VOR0lORV9QQVNTV09SRAogICAgICBwZXJtaXNzaW9uczogewogICAgICAgIHB1Ymxpc2g6IHsKICAgICAgICAgIGFsbG93OiBbCiAgICAgICAgICAgICIkSlMuQVBJLlNUUkVBTS5JTkZPLk9QRU5MSVRfU0lHTkFMUyIsCiAgICAgICAgICAgICIkSlMuQVBJLkNPTlNVTUVSLkNSRUFURS5PUEVOTElUX1NJR05BTFMiLAogICAgICAgICAgICAiJEpTLkFQSS5DT05TVU1FUi5DUkVBVEUuT1BFTkxJVF9TSUdOQUxTLj4iLAogICAgICAgICAgICAiJEpTLkFQSS5DT05TVU1FUi5ERUxFVEUuT1BFTkxJVF9TSUdOQUxTLj4iLAogICAgICAgICAgICAiJEpTLkFQSS5DT05TVU1FUi5JTkZPLk9QRU5MSVRfU0lHTkFMUy4+IiwKICAgICAgICAgICAgIiRKUy5BUEkuQ09OU1VNRVIuTVNHLk5FWFQuT1BFTkxJVF9TSUdOQUxTLj4iCiAgICAgICAgICBdCiAgICAgICAgfQogICAgICAgIHN1YnNjcmliZTogeyBhbGxvdzogWyJfSU5CT1hfRU5HSU5FLj4iXSB9CiAgICAgIH0KICAgIH0KICBdCn0K | base64 -d > /etc/nats/openlit.conf && exec nats-server -c /etc/nats/openlit.conf'`
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/openlit-otlp-observability-stack)
