# Deploy LightRAG 1.5.8 + Neo4j on Railway

GraphRAG: LightRAG with Neo4j knowledge graph, pgvector search and login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightrag-157-neo4j)

## About

LightRAG is an open-source GraphRAG server from HKU. It reads your documents, uses an LLM to build a knowledge graph of entities and relationships, and answers questions by combining graph retrieval with vector search. This template stores the knowledge graph in Neo4j, so you can also explore and query it with Neo4j Browser and Cypher.

This template runs three official images: LightRAG v1.5.8 (`ghcr.io/hkuds/lightrag`), Neo4j 2026.10 Community with APOC, and PostgreSQL 18 with pgvector 0.8.7. The knowledge graph goes to Neo4j (`Neo4JStorage`) over the private network, with Bolt encrypted by TLS. Documents, chunks, the LLM cache, document status and the vectors (HNSW index) go to Postgres. Every service has a volume, so nothing is lost on redeploy. LightRAG's web UI asks for a login with a generated admin password, and the API and Ollama-compatible routes need a generated API key. Neo4j Browser runs over HTTPS and a Bolt TCP proxy is open for drivers (TLS with a self-signed certificate created on the first start, so connect with `bolt+ssc://`), both behind a generated Neo4j password. Postgres is private. Neo4j's memory is capped (512 MB heap, 256 MB page cache). You only enter your OpenAI (or OpenAI-compatible) API key at deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LightRAG | `ghcr.io/hkuds/lightrag:v1.5.8` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg18` | Database |
| Neo4j | `neo4j:2026.10.1-community` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | LightRAG | 0.0.0.0 | Listen address |
| `PORT` | LightRAG | 9621 | Port of the WebUI and API; Railway routes the public domain here |
| `INPUT_DIR` | LightRAG | /data/inputs | Uploaded files on the volume |
| `LLM_MODEL` | LightRAG | gpt-5.4-mini | Chat model used for entity extraction and answers |
| `NEO4J_URI` | LightRAG | - | Neo4j Bolt address on the private network |
| `PROMPT_DIR` | LightRAG | /data/prompts | Custom prompt files on the volume |
| `LLM_BINDING` | LightRAG | openai | LLM provider type. openai works with any OpenAI-compatible API (OpenAI, OpenRouter, Groq, vLLM, LiteLLM...). Other values: azure_openai, gemini, bedrock, ollama |
| `WEBUI_TITLE` | LightRAG | LightRAG | Name shown in the WebUI header, login page and browser tab |
| `WORKING_DIR` | LightRAG | /data/rag_storage | Working directory on the volume |
| `TOKEN_SECRET` | LightRAG | (secret) | Secret that signs WebUI login tokens (JWT). Generated; LightRAG refuses to start with the default one |
| `AUTH_ACCOUNTS` | LightRAG | - | WebUI accounts as user:password pairs, comma-separated. Built from ADMIN_USERNAME and ADMIN_PASSWORD; add more pairs for more users |
| `EMBEDDING_DIM` | LightRAG | 1536 | Vector size of the embedding model (1536 for text-embedding-3-small, 3072 for text-embedding-3-large). Fixed after the first upload |
| `POSTGRES_HOST` | LightRAG | - | Postgres host on the private network |
| `POSTGRES_PORT` | LightRAG | 5432 | Postgres port |
| `POSTGRES_USER` | LightRAG | (secret) | Postgres user |
| `ADMIN_PASSWORD` | LightRAG | (secret) | WebUI login password (generated, letters and digits). Read it here after deploy |
| `ADMIN_USERNAME` | LightRAG | (secret) | WebUI login user name |
| `NEO4J_DATABASE` | LightRAG | neo4j | Neo4j database (Community has one: neo4j) |
| `NEO4J_PASSWORD` | LightRAG | (secret) | Neo4j password |
| `NEO4J_USERNAME` | LightRAG | (secret) | Neo4j user |
| `EMBEDDING_MODEL` | LightRAG | text-embedding-3-small | Embedding model. Choose it before the first upload: changing it later means re-indexing everything |
| `WHITELIST_PATHS` | LightRAG | /health | Paths open without login. Only /health, so the Ollama-compatible /api/* routes need the API key too (upstream default leaves them open) |
| `LIGHTRAG_API_KEY` | LightRAG | (secret) | API key for the REST API and the Ollama-compatible API. Send it as the X-API-Key header (generated) |
| `LLM_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Base URL of the LLM API. For OpenRouter use https://openrouter.ai/api/v1 |
| `SUMMARY_LANGUAGE` | LightRAG | English | Language of extracted entities, summaries and answers |
| `EMBEDDING_BINDING` | LightRAG | openai | Embedding provider type (openai = any OpenAI-compatible API) |
| `POSTGRES_DATABASE` | LightRAG | - | Postgres database |
| `POSTGRES_PASSWORD` | LightRAG | (secret) | Postgres password |
| `RERANK_BY_DEFAULT` | LightRAG | false | No reranker is configured, so queries skip reranking (set RERANK_BINDING and its variables to add one, then remove this) |
| `LIGHTRAG_KV_STORAGE` | LightRAG | PGKVStorage | Key-value store (documents, chunks, LLM cache) |
| `LLM_BINDING_API_KEY` | LightRAG | (secret) | API key of your LLM provider (required). Also used for embeddings unless you change EMBEDDING_BINDING_API_KEY |
| `EMBEDDING_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Base URL of the embedding API |
| `LIGHTRAG_GRAPH_STORAGE` | LightRAG | Neo4JStorage | Knowledge graph store (Neo4j) |
| `LIGHTRAG_VECTOR_STORAGE` | LightRAG | PGVectorStorage | Vector store (pgvector in Postgres) |
| `EMBEDDING_BINDING_API_KEY` | LightRAG | (secret) | API key for embeddings. Defaults to the LLM key |
| `ENTITY_EXTRACTION_USE_JSON` | LightRAG | true | Ask the LLM for JSON during entity extraction (more reliable, upstream recommendation) |
| `POSTGRES_VECTOR_INDEX_TYPE` | LightRAG | HNSW_HALFVEC | pgvector index. HNSW_HALFVEC stores half-precision vectors and supports up to 4000 dimensions (plain HNSW stops at 2000) |
| `LIGHTRAG_DOC_STATUS_STORAGE` | LightRAG | PGDocStatusStorage | Document processing status store |
| `POSTGRES_DB` | Postgres | lightrag | Name of the database created on first start (LightRAG's tables live here) |
| `DATABASE_URL` | Postgres | - | Private connection string for other services in the project (no TLS; Railway's private network is already encrypted) |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser created on first start |
| `PGVECTOR_INIT_SQL` | Postgres | CREATE EXTENSION IF NOT EXISTS vector;
\c template1
CREATE EXTENSION IF NOT EXISTS vector;
 | SQL run once when the data directory is first created: enables the vector extension in the database and in template1 (so new databases get it too) |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the database superuser (generated) |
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

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv PGVECTOR_INIT_SQL > /docker-entrypoint-initdb.d/10-vector.sql && exec docker-entrypoint.sh postgres"`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/bash -c 'D=/data/certificates/bolt; if [ ! -s $D/private.key ] || [ ! -s $D/public.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-neo4j}; mkdir -p $D && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-localhost}" -keyout $D/private.key -out $D/public.crt 2>/dev/null && echo "Bolt TLS: generated a self-signed certificate for $H"; fi; chown -R neo4j:neo4j /data/certificates 2>/dev/null; chmod 600 $D/private.key; echo "Bolt TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $D/public.crt)"; exec tini -g -- /startup/docker-entrypoint.sh neo4j'`
- **Healthcheck:** `/`
- **TCP Proxies:** 7687

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/lightrag-157-neo4j)
