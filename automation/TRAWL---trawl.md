# Deploy TRAWL on Railway

Self-hosted scraping API and MCP server with built-in API key auth.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trawl)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trawl?referralCode=9uHSFr&utm_medium=integration&utm_source=template&utm_campaign=generic)

TRAWL is an open-source, self-hosted web scraping engine for applications and AI agents. It returns page content through a REST API, a FlareSolverr-compatible endpoint, or MCP, and handles supported browser challenges and CAPTCHAs with a built-in Camoufox browser.

Deploy one service with one click. TRAWL runs from the official `ghcr.io/germondai/trawl` image with a single browser, an in-memory clearance cache, and the MCP endpoint enabled. A small gateway runs in the same container and requires an API key on every route except the health check and the dashboard. A persistent volume keeps the dashboard request history across redeploys. No database or provider key is required.

### Get your keys

Railway generates **two different keys** and shows them in the **Trawl** service's **Variables** tab. They stay the same across redeploys. The deployment logs do not print either key.

- `TRAWL_API_KEY` protects the API, the FlareSolverr-compatible endpoint, and MCP.
- `METRICS_DASHBOARD_TOKEN` protects the dashboard history.

### Connect a client

1. Open `https://YOUR-DOMAIN/health` and wait for `"status":"ok"`. This check does not need a key.
2. Copy `TRAWL_API_KEY` and send it as `Authorization: Bearer YOUR_API_KEY` or `X-API-Key: YOUR_API_KEY`. Requests without a valid key receive HTTP 401.
3. For the REST API, send `POST https://YOUR-DOMAIN/scrape` with `{"url":"https://example.com"}` and one of those headers.
4. For MCP, use `https://YOUR-DOMAIN/mcp` as the server URL and add the same `Authorization: Bearer YOUR_API_KEY` header.
5. For FlareSolverr clients such as Prowlarr or Jackett, set the FlareSolverr URL to `https://YOUR-DOMAIN`. The client must send `X-API-Key` or `Authorization`. If it cannot send headers, keep TRAWL on Railway private networking and call `http://trawl.railway.internal:8080` from a client in the same project. The gateway still requires the key on the private network.

### Open the dashboard

1. Open `https://YOUR-DOMAIN/dashboard`.
2. Enter `METRICS_DASHBOARD_TOKEN` when the dashboard asks for it.

The dashboard page loads without the API key. Its data stays protected by `METRICS_DASHBOARD_TOKEN`. `TRAWL_API_KEY` does not unlock the dashboard data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Trawl | `ghcr.io/germondai/trawl:2.0.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | 0.0.0.0 | Bind address for the gateway. Keep 0.0.0.0. |
| `MCP_ENABLED` | true | Enables the /mcp MCP endpoint (still protected by TRAWL_API_KEY). |
| `TRAWL_API_KEY` | (secret) | API key for REST (/scrape, /v1, /stats, /metrics) and MCP (/mcp). Generated automatically by Railway. |
| `METRICS_DB_PATH` | /data/metrics/trawl.sqlite | SQLite file for dashboard history, stored on the /data/metrics volume. |
| `BROWSER_POOL_SIZE` | 1 | Number of Camoufox browsers. Each uses about 350-500 MB. |
| `TELEMETRY_ENABLED` | false | Set to false to disable telemetry. |
| `TRAWL_GATEWAY_B64` | aW1wb3J0IHsgc3Bhd24gfSBmcm9tICJub2RlOmNoaWxkX3Byb2Nlc3MiOwppbXBvcnQgeyBjcmVhdGVIYXNoLCB0aW1pbmdTYWZlRXF1YWwgfSBmcm9tICJub2RlOmNyeXB0byI7Cgpjb25zdCBsb2cgPSAobSkgPT4gY29uc29sZS5sb2coIltyYWlsd2F5LWdhdGV3YXldICIgKyBtKTsKY29uc3QgS0VZID0gKHByb2Nlc3MuZW52LlRSQVdMX0FQSV9LRVkgfHwgIiIpLnRyaW0oKTsKaWYgKEtFWS5sZW5ndGggPCAzMikgewogIGNvbnNvbGUuZXJyb3IoIltyYWlsd2F5LWdhdGV3YXldIFRSQVdMX0FQSV9LRVkgaXMgbWlzc2luZyBvciBzaG9ydGVyIHRoYW4gMzIgY2hhcmFjdGVycyIpOwogIHByb2Nlc3MuZXhpdCgxKTsKfQpjb25zdCBQVUJMSUNfUE9SVCA9IE51bWJlcihwcm9jZXNzLmVudi5QT1JUIHx8IDgwODApOwpjb25zdCBJTlRFUk5BTF9QT1JUID0gUFVCTElDX1BPUlQgPT09IDE4MTkxID8gMTgxOTIgOiAxODE5MTsKY29uc3QgVVBTVFJFQU0gPSAiaHR0cDovLzEyNy4wLjAuMToiICsgSU5URVJOQUxfUE9SVDsKCmNvbnN0IGNoaWxkRW52ID0geyAuLi5wcm9jZXNzLmVudiwgSE9TVDogIjEyNy4wLjAuMSIsIFBPUlQ6IFN0cmluZyhJTlRFUk5BTF9QT1JUKSB9OwpkZWxldGUgY2hpbGRFbnYuVFJBV0xfQVBJX0tFWTsKY29uc3QgY2hpbGQgPSBzcGF3bigiYnVuIiwgWyJydW4iLCAiYXBwcy9hcGkvc3JjL2luZGV4LnRzIl0sIHsgZW52OiBjaGlsZEVudiwgc3RkaW86ICJpbmhlcml0IiB9KTsKCmxldCBzdG9wcGluZyA9IGZhbHNlOwpjb25zdCBzdG9wID0gKHNpZ25hbCkgPT4gewogIHN0b3BwaW5nID0gdHJ1ZTsKICB0cnkgeyBjaGlsZC5raWxsKHNpZ25hbCk7IH0gY2F0Y2gge30KfTsKcHJvY2Vzcy5vbigiU0lHVEVSTSIsICgpID0+IHN0b3AoIlNJR1RFUk0iKSk7CnByb2Nlc3Mub24oIlNJR0lOVCIsICgpID0+IHN0b3AoIlNJR0lOVCIpKTsKY2hpbGQub24oImV4aXQiLCAoY29kZSwgc2lnbmFsKSA9PiB7CiAgbG9nKCJUcmF3bCBleGl0ZWQiICsgKHNpZ25hbCA/ICIgb24gIiArIHNpZ25hbCA6ICIgd2l0aCBjb2RlICIgKyBjb2RlKSk7CiAgcHJvY2Vzcy5leGl0KHN0b3BwaW5nID8gMCA6IChjb2RlID8/IDEpKTsKfSk7CmNoaWxkLm9uKCJlcnJvciIsICgpID0+IHsKICBjb25zb2xlLmVycm9yKCJbcmFpbHdheS1nYXRld2F5XSBjb3VsZCBub3Qgc3RhcnQgVHJhd2wiKTsKICBwcm9jZXNzLmV4aXQoMSk7Cn0pOwoKY29uc3Qgc2hhID0gKHMpID0+IGNyZWF0ZUhhc2goInNoYTI1NiIpLnVwZGF0ZShzLCAidXRmOCIpLmRpZ2VzdCgpOwpjb25zdCBLRVlfSEFTSCA9IHNoYShLRVkpOwpjb25zdCBzYW1lID0gKGNhbmRpZGF0ZSkgPT4gdGltaW5nU2FmZUVxdWFsKHNoYShjYW5kaWRhdGUpLCBLRVlfSEFTSCk7CmZ1bmN0aW9uIGF1dGhvcml6ZWQoaGVhZGVycykgewogIGNvbnN0IGggPSBoZWFkZXJzLmdldCgiYXV0aG9yaXphdGlvbiIpIHx8ICIiOwogIGNvbnN0IG0gPSAvXkJlYXJlclxzKyguKykkL2kuZXhlYyhoLnRyaW0oKSk7CiAgaWYgKG0gJiYgc2FtZShtWzFdLnRyaW0oKSkpIHJldHVybiB0cnVlOwogIGNvbnN0IHggPSBoZWFkZXJzLmdldCgieC1hcGkta2V5Iik7CiAgaWYgKHggJiYgc2FtZSh4LnRyaW0oKSkpIHJldHVybiB0cnVlOwogIHJldHVybiBmYWxzZTsKfQpmdW5jdGlvbiBpc1B1YmxpYyhtZXRob2QsIHBhdGgpIHsKICBpZiAoKG1ldGhvZCA9PT0gIkdFVCIgfHwgbWV0aG9kID09PSAiSEVBRCIpICYmIHBhdGggPT09ICIvaGVhbHRoIikgcmV0dXJuIHRydWU7CiAgaWYgKHBhdGggPT09ICIvZGFzaGJvYXJkIiB8fCBwYXRoLnN0YXJ0c1dpdGgoIi9kYXNoYm9hcmQvIikpIHJldHVybiB0cnVlOwogIHJldHVybiBmYWxzZTsKfQpjb25zdCBIT1AgPSBuZXcgU2V0KFsiY29ubmVjdGlvbiIsICJrZWVwLWFsaXZlIiwgInByb3h5LWF1dGhlbnRpY2F0ZSIsICJwcm94eS1hdXRob3JpemF0aW9uIiwgInByb3h5LWNvbm5lY3Rpb24iLCAidGUiLCAidHJhaWxlciIsICJ0cmFuc2Zlci1lbmNvZGluZyIsICJ1cGdyYWRlIiwgImhvc3QiLCAiY29udGVudC1sZW5ndGgiXSk7Cgpjb25zdCBzZXJ2ZXIgPSBCdW4uc2VydmUoewogIGhvc3RuYW1lOiAiMC4wLjAuMCIsCiAgcG9ydDogUFVCTElDX1BPUlQsCiAgaWRsZVRpbWVvdXQ6IDAsCiAgbWF4UmVxdWVzdEJvZHlTaXplOiA2NCAqIDEwMjQgKiAxMDI0LAogIGFzeW5jIGZldGNoKHJlcSkgewogICAgY29uc3QgdXJsID0gbmV3IFVSTChyZXEudXJsKTsKICAgIGlmICghaXNQdWJsaWMocmVxLm1ldGhvZCwgdXJsLnBhdGhuYW1lKSAmJiAhYXV0aG9yaXplZChyZXEuaGVhZGVycykpIHsKICAgICAgcmV0dXJuIFJlc3BvbnNlLmpzb24oeyBlcnJvcjogIlVuYXV0aG9yaXplZCIgfSwgeyBzdGF0dXM6IDQwMSwgaGVhZGVyczogeyAiY2FjaGUtY29udHJvbCI6ICJuby1zdG9yZSIgfSB9KTsKICAgIH0KICAgIGNvbnN0IGhlYWRlcnMgPSBuZXcgSGVhZGVycygpOwogICAgcmVxLmhlYWRlcnMuZm9yRWFjaCgodiwgaykgPT4geyBpZiAoIUhPUC5oYXMoaykpIGhlYWRlcnMuc2V0KGssIHYpOyB9KTsKICAgIGNvbnN0IGluaXQgPSB7IG1ldGhvZDogcmVxLm1ldGhvZCwgaGVhZGVycywgcmVkaXJlY3Q6ICJtYW51YWwiIH07CiAgICBpZiAocmVxLm1ldGhvZCAhPT0gIkdFVCIgJiYgcmVxLm1ldGhvZCAhPT0gIkhFQUQiICYmIHJlcS5ib2R5KSB7CiAgICAgIGluaXQuYm9keSA9IHJlcS5ib2R5OwogICAgICBpbml0LmR1cGxleCA9ICJoYWxmIjsKICAgIH0KICAgIGxldCB1cHN0cmVhbTsKICAgIHRyeSB7CiAgICAgIHVwc3RyZWFtID0gYXdhaXQgZmV0Y2goVVBTVFJFQU0gKyB1cmwucGF0aG5hbWUgKyB1cmwuc2VhcmNoLCBpbml0KTsKICAgIH0gY2F0Y2ggewogICAgICByZXR1cm4gUmVzcG9uc2UuanNvbih7IGVycm9yOiAiVHJhd2wgaXMgc3RhcnRpbmciIH0sIHsgc3RhdHVzOiA1MDMsIGhlYWRlcnM6IHsgInJldHJ5LWFmdGVyIjogIjIiIH0gfSk7CiAgICB9CiAgICBjb25zdCBvdXQgPSBuZXcgSGVhZGVycyh1cHN0cmVhbS5oZWFkZXJzKTsKICAgIG91dC5kZWxldGUoInRyYW5zZmVyLWVuY29kaW5nIik7CiAgICBvdXQuZGVsZXRlKCJjb25uZWN0aW9uIik7CiAgICBvdXQuZGVsZXRlKCJjb250ZW50LWxlbmd0aCIpOwogICAgcmV0dXJuIG5ldyBSZXNwb25zZShyZXEubWV0aG9kID09PSAiSEVBRCIgPyBudWxsIDogdXBzdHJlYW0uYm9keSwgeyBzdGF0dXM6IHVwc3RyZWFtLnN0YXR1cywgc3RhdHVzVGV4dDogdXBzdHJlYW0uc3RhdHVzVGV4dCwgaGVhZGVyczogb3V0IH0pOwogIH0sCn0pOwpsb2coImxpc3RlbmluZyBvbiBwb3J0ICIgKyBzZXJ2ZXIucG9ydCk7Cg== | Base64-encoded gateway source. Do not edit. |
| `SESSION_CACHE_DRIVER` | memory | Clearance cache driver. memory avoids a Redis service. |
| `METRICS_DASHBOARD_TOKEN` | (secret) | Token for the /dashboard metrics UI and /dashboard/metrics API. Generated automatically by Railway. |

## Configuration

- **Start command:** `/bin/sh -ec 'printf "%s" "$TRAWL_GATEWAY_B64" | base64 -d > /tmp/railway-gateway.js && exec bun /tmp/railway-gateway.js'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/metrics`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/trawl)
