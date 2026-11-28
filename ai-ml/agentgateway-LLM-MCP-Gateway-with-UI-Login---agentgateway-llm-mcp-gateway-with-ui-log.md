# Deploy agentgateway LLM + MCP Gateway with UI Login on Railway

agentgateway LLM and MCP gateway with a login-protected admin UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentgateway-llm-mcp-gateway-with-ui-log)

## About

agentgateway is an open source proxy for AI traffic, written in Rust. It puts one endpoint in front of LLM providers (OpenAI compatible API), MCP servers and agent to agent traffic, with a web UI for models, API keys, budgets, guardrails, policies and request logs.

This template runs the official `ghcr.io/agentgateway/agentgateway:v1.7.0` image with a Railway volume at `/config`, where agentgateway keeps a SQLite database with everything you configure in the UI plus request logs. The official image has no shell and by default serves its UI without any login, so the template adds a small Caddy service in front. Caddy is the only public service: it asks for a username and password on the UI and passes API traffic straight through. The gateway itself stays on the private network. API keys are on from the first boot: the LLM and MCP endpoints refuse requests without the generated key. The UI password, the API key and an internal proxy token are generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Caddy | `caddy:2.11-alpine` | Web service |
| agentgateway | `ghcr.io/agentgateway/agentgateway:v1.7.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Caddy | 8080 | Port Caddy listens on. Railway's healthcheck and the public domain both target it. |
| `UPSTREAM` | Caddy | - | Private address of the agentgateway listener (UI, LLM and MCP share port 4000). |
| `UI_PASSWORD` | Caddy | (secret) | Password for the agentgateway UI login prompt. Generated at deploy; change it here at any time and redeploy this service. |
| `UI_USERNAME` | Caddy | (secret) | Username for the agentgateway UI login prompt. Letters, digits, dot, dash and underscore only. |
| `UI_PROXY_TOKEN` | Caddy | (secret) | Internal token added to UI requests after a successful login. Must equal the value on the agentgateway service. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Caddy | true | Lets the Alpine based Caddy image resolve Railway private (IPv6) hostnames. |
| `PORT` | agentgateway | 15021 | Port Railway's healthcheck probes. 15021 is agentgateway's readiness server (/healthz/ready). The gateway itself listens on 4000 and is reached through the Caddy service; agentgateway does not read PORT. |
| `GEMINI_API_KEY` | agentgateway | (secret) | Optional. Set it, then reference it as $GEMINI_API_KEY in a provider or model API key field in the UI. |
| `OPENAI_API_KEY` | agentgateway | (secret) | Optional. Set it, then reference it as $OPENAI_API_KEY in a provider or model API key field in the UI, so the key itself is never stored in the database. |
| `UI_PROXY_TOKEN` | agentgateway | (secret) | Internal token the Caddy service adds to UI requests after the login prompt. agentgateway refuses UI and config API requests without it, so the UI stays closed even on the private network. You never type this. |
| `ANTHROPIC_API_KEY` | agentgateway | (secret) | Optional. Set it, then reference it as $ANTHROPIC_API_KEY in a provider or model API key field in the UI. |
| `AGENTGATEWAY_API_KEY` | agentgateway | (secret) | API key clients must send as 'Authorization: Bearer <key>' to the LLM endpoints (/v1/...) and the MCP endpoints (/mcp, /sse). Generated at deploy. More LLM keys can be created in the UI under API keys. |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VUlfVVNFUk5BTUU6P1VJX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVSV9QQVNTV09SRDo/VUlfUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke1VJX1BST1hZX1RPS0VOOj9VSV9QUk9YWV9UT0tFTiBpcyByZXF1aXJlZH0iCjogIiR7VVBTVFJFQU06P1VQU1RSRUFNIGlzIHJlcXVpcmVkfSIKSEFTSD0iJChjYWRkeSBoYXNoLXBhc3N3b3JkIC0tcGxhaW50ZXh0ICIkVUlfUEFTU1dPUkQiKSIKY2F0ID4gL2V0Yy9jYWRkeS9DYWRkeWZpbGUgPDxFT0YKewoJYXV0b19odHRwcyBvZmYKCWFkbWluIG9mZgp9CjokUE9SVCB7CgloYW5kbGUgL2dhdGV3YXktaGVhbHRoIHsKCQlyZXNwb25kICJvayIgMjAwCgl9CglAdWkgcGF0aCAvIC91aSAvdWkvKiAvYXBpLyoKCWhhbmRsZSBAdWkgewoJCWJhc2ljX2F1dGggewoJCQkkVUlfVVNFUk5BTUUgJEhBU0gKCQl9CgkJcmV2ZXJzZV9wcm94eSAkVVBTVFJFQU0gewoJCQloZWFkZXJfdXAgLUF1dGhvcml6YXRpb24KCQkJaGVhZGVyX3VwIFgtQWd3LVVpLVRva2VuICIkVUlfUFJPWFlfVE9LRU4iCgkJfQoJfQoJaGFuZGxlIHsKCQlyZXZlcnNlX3Byb3h5ICRVUFNUUkVBTSB7CgkJCWhlYWRlcl91cCAtWC1BZ3ctVWktVG9rZW4KCQkJZmx1c2hfaW50ZXJ2YWwgLTEKCQl9Cgl9Cn0KRU9GCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUK | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/app/agentgateway --config '{"config":{"database":{"url":"sqlite:///config/data.db"},"storage":{"mode":"hybrid"}},"gateways":{"default":{"port":4000}},"llm":{"policies":{"apiKey":{"mode":"strict","keys":[{"key":"${AGENTGATEWAY_API_KEY}"}]}}},"mcp":{"policies":{"apiKey":{"mode":"strict","keys":[{"key":"${AGENTGATEWAY_API_KEY}"}]}}},"ui":{"gateways":"default","policies":{"apiKey":{"mode":"strict","keys":[{"key":"${UI_PROXY_TOKEN}"}],"location":{"header":{"name":"x-agw-ui-token"}}}}}}'`
- **Healthcheck:** `/healthz/ready`
- **Volume:** `/config`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agentgateway-llm-mcp-gateway-with-ui-log)
