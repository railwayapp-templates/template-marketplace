# Deploy Neo4j LLM Graph Builder 0.8.7 on Railway

Neo4j LLM Graph Builder: documents to knowledge graph, GraphRAG chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/neo4j-llm-graph-builder-087)

## About

Neo4j LLM Graph Builder is an open-source app from Neo4j Labs that turns documents into a knowledge graph. An LLM reads your PDFs, Word files, web pages, Wikipedia articles or YouTube transcripts, extracts entities and relationships into Neo4j, and then lets you chat with your documents using vector, graph and hybrid GraphRAG retrieval.

Neo4j Labs publishes no Docker images, so this template builds release v0.8.7 from source on Railway: a React web UI and a FastAPI backend, next to Neo4j 2026.10 Community with APOC. Upstream's only login is Auth0, so the template puts the whole site behind a login (HTTP basic auth with a generated password) and keeps the backend private: the UI forwards API calls to it over Railway's private network. The backend connects to Neo4j server-side with Bolt over TLS, so the database password never reaches the browser. Neo4j keeps its data on a volume, and its Browser (HTTPS) and Bolt TCP proxy (TLS) are protected by a generated password. You only enter your OpenAI API key at deploy. The first build takes about 10 minutes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | `neo4j:2026.10.1-community` | Database |
| Backend | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/llm-graph-builder/backend) | Worker |
| Graph Builder | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/llm-graph-builder/frontend) | Web service |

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
| `PORT` | Backend | 8000 | Port of the backend API on the private network |
| `NEO4J_URI` | Backend | - | Neo4j Bolt address on the private network (TLS, bolt+ssc) |
| `LGB_VERSION` | Backend | v0.8.7 | LLM Graph Builder release tag the image is built from (build argument). Keep it equal on Graph Builder and Backend |
| `IS_EMBEDDING` | Backend | True | Create embeddings for text chunks (needed by the vector chat modes) |
| `KNN_MIN_SCORE` | Backend | 0.94 | Minimum similarity for linking similar chunks |
| `GCS_FILE_CACHE` | Backend | False | Keep uploaded files in Google Cloud Storage (off: files stay on the backend only while processing) |
| `NEO4J_DATABASE` | Backend | neo4j | Neo4j database (Community has one: neo4j) |
| `NEO4J_PASSWORD` | Backend | (secret) | Neo4j password |
| `NEO4J_USERNAME` | Backend | (secret) | Neo4j user |
| `OPENAI_API_KEY` | Backend | (secret) | OpenAI API key (required). Used for graph extraction, chat and embeddings |
| `EMBEDDING_MODEL` | Backend | text-embedding-3-small | Embedding model (text-embedding-3-small: 1536 dimensions; all-MiniLM-L6-v2 for sentence-transformer). Fixed after the first upload |
| `WEB_CONCURRENCY` | Backend | 1 | gunicorn workers. Keep 1: uploads, chat sessions and caches live in one process, and each worker costs memory |
| `ENTITY_EMBEDDING` | Backend | True | Create embeddings for entities (needed by the entity search+vector chat mode) |
| `EMBEDDING_PROVIDER` | Backend | openai | Embedding provider: openai, or sentence-transformer for the local all-MiniLM-L6-v2 model (no key, more RAM). Choose before the first upload |
| `GRAPH_CLEANUP_MODEL` | Backend | openai_gpt_5.4_mini | Model used by the graph clean-up step after extraction |
| `AUTHENTICATION_REQUIRED` | Backend | False | Upstream Auth0 check. Off: the Graph Builder login protects the site and this service has no public domain |
| `GCP_LOG_METRICS_ENABLED` | Backend | False | Send metrics to Google Cloud Logging (off) |
| `DEFAULT_DIFFBOT_CHAT_MODEL` | Backend | openai_gpt_5.4_mini | Chat model used when a graph was built with Diffbot |
| `UPDATE_GRAPH_CHUNKS_PROCESSED` | Backend | 20 | Progress update interval in chunks |
| `LLM_MODEL_CONFIG_OPENAI_GPT_5_5` | Backend | - | Model openai_gpt_5.5 in the UI, as model,api_key |
| `LLM_MODEL_CONFIG_OPENAI_GPT_5_4_MINI` | Backend | - | Model openai_gpt_5.4_mini in the UI, as model,api_key |
| `PORT` | Graph Builder | 8080 | Port nginx listens on; the public domain and the healthcheck use it |
| `LGB_VERSION` | Graph Builder | v0.8.7 | LLM Graph Builder release tag the image is built from (build argument). Keep it equal on Graph Builder and Backend |
| `BACKEND_HOST` | Graph Builder | - | Private address of the Backend service; the web UI forwards /api/ there |
| `BACKEND_PORT` | Graph Builder | - | Port of the Backend service |
| `VITE_BLOOM_URL` | Graph Builder | - | Target of the graph-explore button (build argument): this project's Neo4j Browser |
| `BASIC_AUTH_USER` | Graph Builder | (secret) | Login user name for the web UI (HTTP basic auth on the whole site) |
| `VITE_LLM_MODELS` | Graph Builder | openai_gpt_5.4_mini,openai_gpt_5.5 | Models offered in the UI, comma-separated (build argument). Each needs an LLM_MODEL_CONFIG_* variable on the Backend, e.g. openai_gpt_5.4_mini -> LLM_MODEL_CONFIG_OPENAI_GPT_5_4_MINI. Redeploy after changing |
| `BASIC_AUTH_PASSWORD` | Graph Builder | (secret) | Login password for the web UI (generated, letters and digits). Read it here after deploy |

## Configuration

- **Start command:** `/bin/bash -c 'D=/data/certificates/bolt; if [ ! -s $D/private.key ] || [ ! -s $D/public.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-neo4j}; mkdir -p $D && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-localhost}" -keyout $D/private.key -out $D/public.crt 2>/dev/null && echo "Bolt TLS: generated a self-signed certificate for $H"; fi; chown -R neo4j:neo4j /data/certificates 2>/dev/null; chmod 600 $D/private.key; echo "Bolt TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $D/public.crt)"; exec tini -g -- /startup/docker-entrypoint.sh neo4j'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7687
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Healthcheck:** `/healthz`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/neo4j-llm-graph-builder-087)
