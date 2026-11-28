# Deploy Neo4j MCP 2.1 on Railway

Official Neo4j MCP server: Text2Cypher graph queries for Claude and Cursor

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/neo4j-mcp-21)

## About

Neo4j MCP is the official Model Context Protocol server from Neo4j. It lets Claude, Cursor or any MCP client explore and query a Neo4j graph in plain language (Text2Cypher): the agent reads the schema, writes Cypher, runs it and answers from the results. This template runs it next to a Neo4j 2026.10 Community database, behind a bearer-token proxy.

In HTTP mode the Neo4j MCP server expects every request to carry the Neo4j user and password and the database address. Here the MCP server (`neo4j/mcp:v2.1.2`) is private, and the only public service is a small Caddy proxy that requires `Authorization: Bearer your-token` on every request. The token is generated at deploy. The proxy then adds the Neo4j credentials and the private Bolt address itself, so your clients hold only the token, the database password stays on Railway's private network, and nobody can point the server at another database. The MCP server talks to Neo4j over Bolt encrypted with TLS. Neo4j keeps the graph on a volume, ships with APOC (needed for schema discovery) and has its memory capped (512 MB heap, 256 MB page cache). Neo4j Browser and a Bolt TCP proxy are protected by a generated password. All images are pinned. No LLM API key is needed: your MCP client's model writes the Cypher.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | `neo4j:2026.10.1-community` | Database |
| Token Proxy | `caddy:2.11.9-alpine` | Web service |
| Neo4j MCP | `neo4j/mcp:v2.1.2` | Database |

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
		rewrite /mcp /db/{$NEO4J_DATABASE}/mcp
		rewrite /mcp/ /db/{$NEO4J_DATABASE}/mcp
		reverse_proxy {$UPSTREAM_URL} {
			flush_interval -1
			header_up Authorization "Basic {$NEO4J_BASIC_AUTH}"
			header_up X-Neo4j-MCP-URI "{$NEO4J_BOLT_URL}"
		}
	}

	handle {
		header WWW-Authenticate "Bearer"
		respond "Unauthorized" 401
	}
} | Caddy configuration written to /etc/caddy/Caddyfile at every start. {$VAR} reads a variable of this service. Default: /healthz open, everything else needs the token; /mcp is rewritten to /db/<NEO4J_DATABASE>/mcp; the proxy sets the Neo4j credentials and Bolt address for the MCP server, so clients only send the token |
| `NEO4J_USER` | Token Proxy | (secret) | Neo4j user the MCP server acts as, taken from the Neo4j service |
| `PUBLIC_URL` | Token Proxy | - | Public HTTPS address of the proxy. Send requests here with the token |
| `PROXY_TOKEN` | Token Proxy | (secret) | Bearer token every request must send as 'Authorization: Bearer <token>' (generated, 48 letters and digits). Change it to rotate; letters and digits only, at least 32 |
| `UPSTREAM_URL` | Token Proxy | - | Private address of the service behind the proxy, e.g. http://${{App.RAILWAY_PRIVATE_DOMAIN}}:8000. The proxy forwards every authorized request there |
| `NEO4J_BOLT_URL` | Token Proxy | - | Bolt address of Neo4j on the private network (TLS, self-signed certificate). Sent to the MCP server as X-Neo4j-MCP-URI; a header sent by the client is overwritten |
| `NEO4J_DATABASE` | Token Proxy | neo4j | Database the /mcp endpoint uses (Neo4j Community has one: neo4j) |
| `NEO4J_PASSWORD` | Token Proxy | (secret) | Neo4j password, taken from the Neo4j service. The proxy sends it to the MCP server on the private network only |
| `PORT` | Neo4j MCP | 8000 | Port Railway's healthcheck (/healthz) uses |
| `NEO4J_MCP_HTTP_HOST` | Neo4j MCP | [::] | Listen address. [::] listens on IPv4 and IPv6 (Railway's private network is IPv6). No public domain: the Token Proxy is the only way in |
| `NEO4J_MCP_HTTP_PORT` | Neo4j MCP | 8000 | Port on the private network. The proxy's UPSTREAM_URL points here (the image runs as a non-root user, so it must be above 1024) |
| `NEO4J_MCP_LOG_LEVEL` | Neo4j MCP | info | Log level: debug, info, notice, warning, error |
| `NEO4J_MCP_READ_ONLY` | Neo4j MCP | false | true hides the write-cypher tool, so agents can only read. false lets them create and change data |
| `NEO4J_MCP_TELEMETRY` | Neo4j MCP | false | Anonymous usage telemetry sent to Neo4j. Off |
| `NEO4J_MCP_TRANSPORT_MODE` | Neo4j MCP | http | MCP transport: http (streamable HTTP at /db/<database>/mcp). Do not change |
| `NEO4J_MCP_HTTP_ALLOWED_URIS` | Neo4j MCP | - | Neo4j hosts this server may connect to (host:port). Only the Neo4j service in this project |
| `NEO4J_MCP_SCHEMA_SAMPLE_SIZE` | Neo4j MCP | 100 | Nodes sampled per label by get-schema. Lower it on large graphs if get-schema is slow |

## Configuration

- **Start command:** `/bin/bash -c 'D=/data/certificates/bolt; if [ ! -s $D/private.key ] || [ ! -s $D/public.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-neo4j}; mkdir -p $D && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-localhost}" -keyout $D/private.key -out $D/public.crt 2>/dev/null && echo "Bolt TLS: generated a self-signed certificate for $H"; fi; chown -R neo4j:neo4j /data/certificates 2>/dev/null; chmod 600 $D/private.key; echo "Bolt TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $D/public.crt)"; exec tini -g -- /startup/docker-entrypoint.sh neo4j'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7687
- **Volume:** `/data`
- **Start command:** `sh -c 'if [ ${#PROXY_TOKEN} -lt 32 ]; then echo "Token Proxy: PROXY_TOKEN must be at least 32 characters" >&2; exit 1; fi; case "$PROXY_TOKEN" in *[!A-Za-z0-9]*) echo "Token Proxy: PROXY_TOKEN must contain letters and digits only" >&2; exit 1;; esac; if [ -z "$UPSTREAM_URL" ]; then echo "Token Proxy: UPSTREAM_URL is empty" >&2; exit 1; fi; if [ -z "$NEO4J_PASSWORD" ]; then echo "Token Proxy: NEO4J_PASSWORD is empty" >&2; exit 1; fi; export NEO4J_BASIC_AUTH=$(printf "%s:%s" "$NEO4J_USER" "$NEO4J_PASSWORD" | base64 | tr -d "\n"); printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && echo "Token Proxy: forwarding to $UPSTREAM_URL" && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/neo4j-mcp-21)
