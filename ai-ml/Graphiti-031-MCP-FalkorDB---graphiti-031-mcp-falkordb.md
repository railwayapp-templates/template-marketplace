# Deploy Graphiti 0.31 MCP + FalkorDB on Railway

Graphiti agent memory MCP server, FalkorDB knowledge graph, token auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/graphiti-031-mcp-falkordb)

## About

Graphiti is Zep's open-source temporal knowledge graph for AI agent memory. Agents send it what they learn, an LLM extracts entities and facts, and Graphiti stores them with the time each fact was valid. Claude, Cursor or any MCP client can then search that memory. This template runs the official Graphiti MCP server with FalkorDB inside one container, behind a bearer-token proxy.

Upstream's MCP server has no authentication: Zep calls it a reference implementation and warns not to expose it to an untrusted network. Here the Graphiti service (`zepai/knowledge-graph-mcp:1.1.3-graphiti-0.31.2`, which bundles the FalkorDB graph database) is private. The only public service is a small Caddy proxy that requires `Authorization: Bearer your-token` on every request. The token is generated at deploy. Responses stream through without buffering (MCP streamable HTTP). The template replaces the image's start script so that FalkorDB listens on localhost only, writes an append-only file to the volume (so a redeploy loses at most about a second of writes), and doesn't start the unauthenticated FalkorDB Browser. Two services, about 0.3 GB of RAM at idle. You only enter your OpenAI (or OpenAI-compatible) API key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Token Proxy | `caddy:2.11.9-alpine` | Web service |
| Graphiti | `zepai/knowledge-graph-mcp:1.1.3-graphiti-0.31.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Token Proxy | 8080 | Port the proxy listens on; Railway routes the public domain and the healthcheck here |
| `MCP_URL` | Token Proxy | - | MCP endpoint for Claude, Cursor and other clients. Send the header Authorization: Bearer <PROXY_TOKEN> |
| `CADDYFILE` | Token Proxy | {
	admin off
	auto_https off
	persist_config off
}

:{$PORT} {
	handle /healthz {
		respond "ok" 200
	}

	@authorized header_regexp Authorization "^[Bb][Ee][Aa][Rr][Ee][Rr] {$PROXY_TOKEN}$"
	handle @authorized {
		rewrite /mcp/ /mcp
		reverse_proxy {$UPSTREAM_URL} {
			flush_interval -1
			header_up -Authorization
		}
	}

	handle {
		header WWW-Authenticate "Bearer"
		respond "Unauthorized" 401
	}
} | Caddy configuration written to /etc/caddy/Caddyfile at every start. {$VAR} reads a variable of this service. Default: /healthz open, everything else needs the token, /mcp/ is rewritten to /mcp, responses are streamed (no buffering) |
| `PUBLIC_URL` | Token Proxy | - | Public HTTPS address of the proxy. Send requests here with the token |
| `PROXY_TOKEN` | Token Proxy | (secret) | Bearer token every request must send as 'Authorization: Bearer <token>' (generated, 48 letters and digits). Change it to rotate; letters and digits only, at least 32 |
| `UPSTREAM_URL` | Token Proxy | - | Private address of the service behind the proxy, e.g. http://${{App.RAILWAY_PRIVATE_DOMAIN}}:8000. The proxy forwards every authorized request there |
| `PORT` | Graphiti | 8000 | Port Railway's healthcheck (/health) uses |
| `MODEL_NAME` | Graphiti | gpt-5.4-mini | Chat model that extracts entities and facts from every memory you add. Needs structured output (JSON schema) support |
| `FALKORDB_URI` | Graphiti | redis://localhost:6379 | FalkorDB inside this container (localhost only, not reachable from other services) |
| `SERVER__HOST` | Graphiti | 0.0.0.0 | Listen address. 0.0.0.0: Railway's healthcheck and the proxy connect over IPv4 (:: would be IPv6 only in this server and fails the healthcheck). No domain, so the proxy is the only way in |
| `SERVER__PORT` | Graphiti | 8000 | MCP server port on the private network. The proxy's UPSTREAM_URL points here |
| `EMBEDDER_MODEL` | Graphiti | text-embedding-3-small | Embedding model. Keep it fixed after the first memory: the stored vectors are 1536-dimensional (text-embedding-3-small) |
| `OPENAI_API_KEY` | Graphiti | (secret) | Your OpenAI API key (required). Graphiti uses it for entity extraction (LLM) and embeddings. Any OpenAI-compatible provider works with OPENAI_API_URL |
| `OPENAI_API_URL` | Graphiti | https://api.openai.com/v1 | Base URL of the OpenAI-compatible API used for the LLM and embeddings |
| `SEMAPHORE_LIMIT` | Graphiti | 5 | How many memories are processed in parallel. Lower it (1-2) if your LLM provider returns 429 rate-limit errors, raise it on high API tiers |
| `FALKORDB_DATABASE` | Graphiti | default_db | FalkorDB graph name |
| `GRAPHITI_GROUP_ID` | Graphiti | main | Default namespace (group_id) for memories when a client does not pass one. Use one group per user or project to keep memories apart |
| `SERVER__TRANSPORT` | Graphiti | http | MCP transport: http (streamable HTTP at /mcp). Do not change |
| `DATABASE__PROVIDER` | Graphiti | falkordb | Graph database backend: falkordb, running inside this service on localhost |
| `GRAPHITI_TELEMETRY_ENABLED` | Graphiti | false | Anonymous usage telemetry of graphiti-core. Off |

## Configuration

- **Start command:** `sh -c 'if [ ${#PROXY_TOKEN} -lt 32 ]; then echo "Token Proxy: PROXY_TOKEN must be at least 32 characters" >&2; exit 1; fi; case "$PROXY_TOKEN" in *[!A-Za-z0-9]*) echo "Token Proxy: PROXY_TOKEN must contain letters and digits only" >&2; exit 1;; esac; if [ -z "$UPSTREAM_URL" ]; then echo "Token Proxy: UPSTREAM_URL is empty" >&2; exit 1; fi; printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && echo "Token Proxy: forwarding to $UPSTREAM_URL" && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'redis-server --loadmodule /var/lib/falkordb/bin/falkordb.so --bind 127.0.0.1 ::1 --port 6379 --dir /var/lib/falkordb/data --appendonly yes --appendfsync everysec --daemonize yes && until redis-cli -p 6379 ping >/dev/null 2>&1; do sleep 1; done && echo "FalkorDB ready (append-only file on the volume)" && cd /app/mcp && exec /root/.local/bin/uv run --no-sync main.py'`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/falkordb/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/graphiti-031-mcp-falkordb)
