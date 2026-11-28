# Deploy FalkorDB 6.2.1 on Railway

FalkorDB graph database for GraphRAG and agent memory, Browser, TLS, AOF

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/falkordb-604)

## About

FalkorDB is a fast graph database built as a Redis module. You store data as nodes and relationships and query it with Cypher. It is popular as the knowledge graph behind GraphRAG and AI agent memory (Graphiti, the FalkorDB GraphRAG SDK, LangChain, LlamaIndex), and it also does vector search. This template runs FalkorDB 6.2.1 (the new Rust engine) with the FalkorDB Browser behind a login and a TLS-encrypted, password-protected port for your clients.

FalkorDB speaks the Redis protocol, so it needs a password, a persistent volume, and a port your clients can reach. Railway's TCP proxy forwards raw TCP without encryption, so a plain Redis port on the proxy sends the password and your data across the internet in cleartext. Other FalkorDB templates run the unpinned `latest` tag, which jumped from the 4.x C engine to the 6.0 Rust engine in September 2026, and keep data only in Redis's default snapshots.

This template runs the official `falkordb/falkordb:6.2.1-redis` image with a generated password, a volume, and append-only persistence (AOF, synced every second, plus snapshots). On the first start it creates a self-signed certificate on the volume, so the TCP proxy accepts TLS (`rediss://`) only. Services in the same project use the private network. The FalkorDB Browser, bundled in the image, is on the public HTTPS domain and asks for the database password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FalkorDB | `falkordb/falkordb:6.2.1-redis` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port of the FalkorDB Browser; the public domain and Railway's healthcheck use it |
| `DB_USER` | (secret) | Database user. FalkorDB uses the Redis default user. Reference it as ${{FalkorDB.DB_USER}} |
| `PUBLIC_URL` | - | Connection URL for clients outside Railway (TCP proxy, TLS with a self-signed certificate, password). Use rediss:// and skip certificate verification, or check the fingerprint from the deploy log |
| `REDIS_ARGS` | - | Redis server flags read by the image: password, plaintext port 6379 (private network and the Browser), TLS port 6380 (TCP proxy) with the self-signed certificate, IPv4+IPv6 bind, AOF persistence. Keep --requirepass |
| `AUTH_SECRET` | (secret) | Signs Browser session cookies (generated, fixed so it never falls back to a per-container random value). After a redeploy the Browser asks you to log in again |
| `BROWSER_URL` | - | FalkorDB Browser. Log in with host localhost, port 6379, user default and DB_PASSWORD |
| `DB_PASSWORD` | (secret) | Password of the default user (generated, letters and digits). Every connection needs it: the TCP proxy, the private network and the Browser login. Change it here and redeploy |
| `PRIVATE_URL` | - | Connection URL for services in this Railway project (private network, plaintext, password). Reference it as ${{FalkorDB.PRIVATE_URL}} |
| `NEXTAUTH_URL` | - | Public address of the Browser, used for login redirects |
| `PRIVATE_HOST` | - | Private host name for clients that take host and port separately (port 6379). Reference it as ${{FalkorDB.PRIVATE_HOST}} |
| `FALKORDB_HOST` | localhost | Host pre-filled in the Browser login form (the database in the same container). Never add FALKORDB_PASSWORD or FALKORDB_CONNECTION_URL: the Browser would then log anyone in |
| `FALKORDB_PORT` | 6379 | Port pre-filled in the Browser login form (plaintext port inside the container) |
| `ENCRYPTION_KEY` | - | Encrypts credentials the Browser stores (generated). Kept across redeploys |
| `FALKORDB_AUTO_CONNECT` | false | Keep false: the Browser shows its login form and asks for the password |

## Configuration

- **Start command:** `/bin/sh -c 'D=/var/lib/falkordb/data/tls; if [ ! -s $D/server.key ] || [ ! -s $D/server.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-falkordb}; mkdir -p $D && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-falkordb.railway.internal},DNS:localhost" -keyout $D/server.key -out $D/server.crt 2>/dev/null && echo "TLS: generated a self-signed certificate for $H"; fi; chown -R 999:999 /var/lib/falkordb/data; chmod 600 $D/server.key; echo "TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $D/server.crt)"; export SKIP_FIX_PERMS=1; exec /var/lib/falkordb/bin/run.sh'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 6380
- **Volume:** `/var/lib/falkordb/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/falkordb-604)
