# Deploy Graphiti 0.31 MCP + Neo4j on Railway

Graphiti agent memory MCP server on Neo4j: knowledge graph, token auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/graphiti-031-mcp-neo4j)

## About

Graphiti is Zep's open-source temporal knowledge graph for AI agent memory. Agents send it what they learn, an LLM extracts entities and facts, and Graphiti stores them in Neo4j with the time each fact was valid. Claude, Cursor or any MCP client can then search that memory. This template runs the official Graphiti MCP server behind a bearer-token proxy.

Upstream's MCP server has no authentication: Zep calls it a reference implementation and warns not to expose it to an untrusted network. Other Graphiti templates put it on a public domain anyway. Here the MCP server (`zepai/knowledge-graph-mcp:1.1.3-graphiti-0.31.2`) is private, and the only public service is a small Caddy proxy that requires `Authorization: Bearer your-token` on every request. The token is generated at deploy. Responses stream through without buffering (MCP streamable HTTP). Graphiti talks to Neo4j 2026.10 Community over the private network with Bolt encrypted by TLS. Neo4j keeps the graph on a volume, and its memory is capped (512 MB heap, 256 MB page cache). Neo4j Browser and a Bolt TCP proxy are protected by a generated password. All images are pinned. You only enter your OpenAI (or OpenAI-compatible) API key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | `neo4j:2026.10.1-community` | Database |
| Graphiti | `zepai/knowledge-graph-mcp:1.1.3-graphiti-0.31.2-standalone` | Worker |
| Token Proxy | `caddy:2.11.9-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Neo4j | 7474 | Port of Neo4j Browser and the HTTP API; Railway's healthcheck uses it |
| `DB_USER` | Neo4j | (secret) | Database user. Neo4j Community has one admin user, neo4j. Reference it as ${{Neo4j.DB_USER}} |
| `BOLT_URL` | Neo4j | - | Bolt address for services in this Railway project (private network, TLS with the self-signed certificate, so the scheme is bolt+ssc). Reference it as ${{Neo4j.BOLT_URL}} |
| `HTTP_URL` | Neo4j | - | HTTP API (Query API at /db/neo4j/query/v2) for services in this Railway project. Reference it as ${{Neo4j.HTTP_URL}} |
| `NEO4J_AUTH` | Neo4j | - | Initial credentials in user/password form, read by the image on the first start only |
| `BROWSER_URL` | Neo4j | - | Neo4j Browser link with the connection form filled in (https protocol, port 443). Open it and enter DB_PASSWORD |
| `DB_PASSWORD` | Neo4j | (secret) | Password of the neo4j user (generated, letters and digits). Set on the first start only; change it later with ALTER USER in Cypher, then update this value |
| `NEO4J_PLUGINS` | Neo4j | ["apoc"] | Plugins loaded at start. APOC core ships inside the image, so nothing is downloaded |
| `BOLT_PUBLIC_URL` | Neo4j | - | Bolt address for drivers outside Railway (TCP proxy, TLS with a self-signed certificate, password-protected). Use bolt+ssc:// or neo4j+ssc:// |
| `NEO4J_server_bolt_tls__level` | Neo4j | REQUIRED | Bolt encryption: REQUIRED refuses plaintext Bolt, so the TCP proxy and the private network both use TLS (bolt+ssc://). OPTIONAL also accepts plaintext |
| `NEO4J_dbms_ssl_policy_bolt_enabled` | Neo4j | true | Turn on the Bolt TLS policy. The start command creates a self-signed certificate on the volume on the first start |
| `NEO4J_server_memory_heap_max__size` | Neo4j | 512m | JVM heap limit. 512m fits Hobby; raise it with more data or heavier queries |
| `NEO4J_server_memory_pagecache_size` | Neo4j | 256m | Page cache for graph data and indexes. Ideally about the size of your store on disk |
| `NEO4J_server_default__listen__address` | Neo4j | :: | Listen on IPv6 and IPv4, so Railway's private network (IPv6) reaches Bolt and HTTP |
| `NEO4J_server_memory_heap_initial__size` | Neo4j | 512m | JVM heap at start. Keep it equal to the max size |
| `NEO4J_dbms_ssl_policy_bolt_client__auth` | Neo4j | NONE | Clients don't need certificates; they log in with the password |
| `NEO4J_dbms_ssl_policy_bolt_base__directory` | Neo4j | /data/certificates/bolt | Folder with private.key and public.crt for Bolt TLS, on the volume so the certificate survives redeploys. Replace the files with your own to use a trusted certificate |
| `PORT` | Graphiti | 8000 | Port Railway's healthcheck (/health) uses |
| `NEO4J_URI` | Graphiti | - | Bolt address of Neo4j on the private network (TLS, self-signed certificate) |
| `MODEL_NAME` | Graphiti | gpt-5.4-mini | Chat model that extracts entities and facts from every memory you add. Needs structured output (JSON schema) support |
| `NEO4J_USER` | Graphiti | (secret) | Neo4j user |
| `SERVER__HOST` | Graphiti | 0.0.0.0 | Listen address. 0.0.0.0: Railway's healthcheck and the proxy connect over IPv4 (:: would be IPv6 only in this server and fails the healthcheck). No domain, so the proxy is the only way in |
| `SERVER__PORT` | Graphiti | 8000 | MCP server port on the private network. The proxy's UPSTREAM_URL points here |
| `EMBEDDER_MODEL` | Graphiti | text-embedding-3-small | Embedding model. Keep it fixed after the first memory: the stored vectors are 1536-dimensional (text-embedding-3-small) |
| `NEO4J_DATABASE` | Graphiti | neo4j | Neo4j database name (Community has one: neo4j) |
| `NEO4J_PASSWORD` | Graphiti | (secret) | Neo4j password, taken from the Neo4j service |
| `OPENAI_API_KEY` | Graphiti | (secret) | Your OpenAI API key (required). Graphiti uses it for entity extraction (LLM) and embeddings. Any OpenAI-compatible provider works with OPENAI_API_URL |
| `OPENAI_API_URL` | Graphiti | https://api.openai.com/v1 | Base URL of the OpenAI-compatible API used for the LLM and embeddings |
| `SEMAPHORE_LIMIT` | Graphiti | 5 | How many memories are processed in parallel. Lower it (1-2) if your LLM provider returns 429 rate-limit errors, raise it on high API tiers |
| `GRAPHITI_GROUP_ID` | Graphiti | main | Default namespace (group_id) for memories when a client does not pass one. Use one group per user or project to keep memories apart |
| `SERVER__TRANSPORT` | Graphiti | http | MCP transport: http (streamable HTTP at /mcp). Do not change |
| `DATABASE__PROVIDER` | Graphiti | neo4j | Graph database backend: neo4j (the Neo4j service in this project) |
| `GRAPHITI_TELEMETRY_ENABLED` | Graphiti | false | Anonymous usage telemetry of graphiti-core. Off |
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

## Configuration

- **Start command:** `/bin/bash -c 'D=/data/certificates/bolt; if [ ! -s $D/private.key ] || [ ! -s $D/public.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-neo4j}; mkdir -p $D && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-localhost}" -keyout $D/private.key -out $D/public.crt 2>/dev/null && echo "Bolt TLS: generated a self-signed certificate for $H"; fi; chown -R neo4j:neo4j /data/certificates 2>/dev/null; chmod 600 $D/private.key; echo "Bolt TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $D/public.crt)"; exec tini -g -- /startup/docker-entrypoint.sh neo4j'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7687
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Start command:** `sh -c 'if [ ${#PROXY_TOKEN} -lt 32 ]; then echo "Token Proxy: PROXY_TOKEN must be at least 32 characters" >&2; exit 1; fi; case "$PROXY_TOKEN" in *[!A-Za-z0-9]*) echo "Token Proxy: PROXY_TOKEN must contain letters and digits only" >&2; exit 1;; esac; if [ -z "$UPSTREAM_URL" ]; then echo "Token Proxy: UPSTREAM_URL is empty" >&2; exit 1; fi; printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && echo "Token Proxy: forwarding to $UPSTREAM_URL" && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/graphiti-031-mcp-neo4j)
