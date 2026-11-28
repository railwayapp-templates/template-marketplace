# Deploy promptfoo Eval Server + Auth Gateway on Railway

promptfoo eval server behind a login gateway, with a write-only CI upload

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/promptfoo-eval-server-auth-gateway)

## About

promptfoo is an open-source CLI and web UI for testing LLM prompts, models and agents: evals, side-by-side comparisons, assertions, and red teaming. This template runs the official promptfoo self-hosted server so your team and your CI can push eval results to one private dashboard.

The self-hosted promptfoo server has no login of its own: anyone who reaches it can read every eval and run evals with your provider keys. This template keeps the official `ghcr.io/promptfoo/promptfoo:0.125.1` image on Railway's private network with no public domain, and puts a Caddy basic auth gateway in front of it. The gateway has two logins. The admin login opens the web UI and the full API. The upload login can only send results the way `promptfoo share` does, so the secret you put in CI cannot read your evals or start jobs. Evals live in SQLite on a Railway volume and survive redeploys. The server's own Share button, which would upload to the public promptfoo cloud, is turned off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| promptfoo | `ghcr.io/promptfoo/promptfoo:0.125.1` | Database |
| promptfoo-gateway | `caddy:2.11-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | promptfoo | 3000 | Port Railway healthchecks probe. Must equal API_PORT (3000). |
| `API_PORT` | promptfoo | 3000 | Port the promptfoo server listens on (read by getDefaultPort). The server calls listen(port) with no host, so Node binds :: dual stack and the gateway reaches it over the private network. |
| `OPENAI_API_KEY` | promptfoo | (secret) | Optional. Only needed to run evals from the web UI eval creator. Uploading results with promptfoo share needs no provider key. Anyone with the gateway admin login can spend this key. |
| `ANTHROPIC_API_KEY` | promptfoo | (secret) | Optional. Same as OPENAI_API_KEY, for Anthropic models in the web UI eval creator. |
| `PROMPTFOO_CONFIG_DIR` | promptfoo | /home/promptfoo/.promptfoo | Where promptfoo keeps promptfoo.db (SQLite), blobs/ and media/. Must equal the volume mount. Set explicitly because RAILWAY_RUN_UID=0 makes HOME=/root, which would otherwise move the database off the volume. |
| `PROMPTFOO_DISABLE_UPDATE` | promptfoo | true | Turns off the npm update check. Upgrade by changing the image tag instead. |
| `PROMPTFOO_DISABLE_SHARING` | promptfoo | true | Disables the server-side Share button. Without it, Share in the web UI uploads the eval to the public promptfoo.app cloud. Teammates with the gateway admin login can open eval URLs on this instance directly. Uploads FROM the CLI to this server are not affected. |
| `PROMPTFOO_DISABLE_TELEMETRY` | promptfoo | true | Turns off anonymous usage telemetry to promptfoo. |
| `PROMPTFOO_DISABLE_REMOTE_GENERATION` | promptfoo | false | Optional. true stops the red team features from calling promptfoo hosted generation and grading (keeps prompts on your infrastructure, but most red team plugins then need your own provider). |
| `PORT` | promptfoo-gateway | 8080 | Gateway listen port and public domain target. |
| `UPSTREAM` | promptfoo-gateway | - | Private address of the promptfoo service. promptfoo has no login of its own, so it has no public domain and is only reachable through this gateway. |
| `ADMIN_PASSWORD` | promptfoo-gateway | (secret) | Generated full access password. Anyone with it can read every eval and run evals with the server provider keys, so treat it like a root password. |
| `ADMIN_USERNAME` | promptfoo-gateway | (secret) | Full access login for the web UI and the whole API. No spaces. |
| `UPLOAD_PASSWORD` | promptfoo-gateway | (secret) | Generated upload only password. It can ONLY call POST /api/eval and POST /api/eval/<id>/results (exactly what promptfoo share sends); every other request with it gets 401, so a leaked CI secret cannot read your evals. |
| `UPLOAD_USERNAME` | promptfoo-gateway | (secret) | Upload only login for CI. Must differ from ADMIN_USERNAME. No spaces. |
| `PROMPTFOO_REMOTE_API_BASE_URL` | promptfoo-gateway | - | Copy this into your CI or shell as PROMPTFOO_REMOTE_API_BASE_URL. The promptfoo CLI turns the user:password in the URL into a Basic auth header, so promptfoo share uploads here. Not read by the gateway itself. |
| `PROMPTFOO_REMOTE_APP_BASE_URL` | promptfoo-gateway | - | Copy this as PROMPTFOO_REMOTE_APP_BASE_URL so the link promptfoo share prints points at this gateway. Not read by the gateway itself. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | promptfoo-gateway | true | Alpine image: enables resolution of *.railway.internal. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/home/promptfoo/.promptfoo`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgcHJvbXB0Zm9vLWdhdGV3YXkgc3RhcnQgc2NyaXB0IChjYWRkeToyLjExLWFscGluZSkuIEVtYmVkZGVkIGJhc2U2NCBpbiBzZXJpYWxpemVkLWNvbmZpZy5qc29uOgojICAgYmFzZTY0IDwgZ2F0ZXdheS1zdGFydC5zaCB8IHRyIC1kICdcbicKIyBUd28gY3JlZGVudGlhbHM6CiMgICBBRE1JTl8qICA6IGZ1bGwgYWNjZXNzICh3ZWIgVUkgKyB3aG9sZSBBUEkpLgojICAgVVBMT0FEXyogOiB3cml0ZSBvbmx5LiBNYXkgT05MWSBjYWxsIHRoZSB0d28gZW5kcG9pbnRzIGBwcm9tcHRmb28gc2hhcmVgIHVzZXMKIyAgICAgICAgICAgICAgKFBPU1QgL2FwaS9ldmFsIGFuZCBQT1NUIC9hcGkvZXZhbC88aWQ+L3Jlc3VsdHMpLiBQdXQgdGhpcyBvbmUgaW4gQ0kuCnNldCAtZQo6ICIke1BPUlQ6P1BPUlQgaXMgcmVxdWlyZWR9Igo6ICIke1VQU1RSRUFNOj9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCjogIiR7QURNSU5fVVNFUk5BTUU6P0FETUlOX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtBRE1JTl9QQVNTV09SRDo/QURNSU5fUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke1VQTE9BRF9VU0VSTkFNRTo/VVBMT0FEX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVUExPQURfUEFTU1dPUkQ6P1VQTE9BRF9QQVNTV09SRCBpcyByZXF1aXJlZH0iCmlmIFsgIiRBRE1JTl9VU0VSTkFNRSIgPSAiJFVQTE9BRF9VU0VSTkFNRSIgXTsgdGhlbgogIGVjaG8gIkFETUlOX1VTRVJOQU1FIGFuZCBVUExPQURfVVNFUk5BTUUgbXVzdCBiZSBkaWZmZXJlbnQiID4mMgogIGV4aXQgMQpmaQpBRE1JTl9IQVNIPSIkKGNhZGR5IGhhc2gtcGFzc3dvcmQgLS1wbGFpbnRleHQgIiRBRE1JTl9QQVNTV09SRCIpIgpVUExPQURfSEFTSD0iJChjYWRkeSBoYXNoLXBhc3N3b3JkIC0tcGxhaW50ZXh0ICIkVVBMT0FEX1BBU1NXT1JEIikiCmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8RU9GCnsKICBhdXRvX2h0dHBzIG9mZgogIGFkbWluIG9mZgogIHNlcnZlcnMgewogICAgcHJvdG9jb2xzIGgxIGgyYwogIH0KfQo6JHtQT1JUfSB7CiAgaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7CiAgICByZXNwb25kICJvayIgMjAwCiAgfQogIEB1cGxvYWQgewogICAgbWV0aG9kIFBPU1QKICAgIHBhdGhfcmVnZXhwIHVwbG9hZCBeL2FwaS9ldmFsKC9bXi9dKy9yZXN1bHRzKT8vP1wkCiAgfQogIGhhbmRsZSBAdXBsb2FkIHsKICAgIGJhc2ljX2F1dGggewogICAgICAke0FETUlOX1VTRVJOQU1FfSAke0FETUlOX0hBU0h9CiAgICAgICR7VVBMT0FEX1VTRVJOQU1FfSAke1VQTE9BRF9IQVNIfQogICAgfQogICAgcmV2ZXJzZV9wcm94eSAke1VQU1RSRUFNfQogIH0KICBoYW5kbGUgewogICAgYmFzaWNfYXV0aCB7CiAgICAgICR7QURNSU5fVVNFUk5BTUV9ICR7QURNSU5fSEFTSH0KICAgIH0KICAgIHJldmVyc2VfcHJveHkgJHtVUFNUUkVBTX0KICB9Cn0KRU9GCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUK | base64 -d > /tmp/gateway-start.sh && exec sh /tmp/gateway-start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/promptfoo-eval-server-auth-gateway)
