# Deploy LightRAG + Neo4j on Railway

Graph RAG with Neo4j and Open WebUI: chat with your documents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lightrag-neo4j)

## About

LightRAG is an open-source, graph-based RAG framework from HKU Data Science Lab and a lighter, faster alternative to Microsoft GraphRAG. Upload your documents and LightRAG uses an LLM to extract entities and relationships into a knowledge graph, then answers questions by combining graph traversal with vector search. This template stores that graph in Neo4j, keeps vectors in PostgreSQL with pgvector, and adds Open WebUI so anyone can chat with the knowledge base like ChatGPT.

LightRAG needs four kinds of storage: key-value data, vector embeddings, document processing status and the knowledge graph itself. Its file-based defaults are meant for local testing, so this template wires production backends instead: Neo4j holds the knowledge graph, and Railway PostgreSQL holds everything else, with LightRAG enabling the pgvector extension itself on first start. Open WebUI connects to LightRAG's Ollama-compatible API and shows it as a chat model. Every password, API key and signing secret is generated at deploy time, and the services talk over Railway's private network. Neo4j and Postgres have no public domain. LightRAG normally leaves its Ollama-compatible routes open even with authentication enabled; because those routes call your LLM, this template locks them behind the API key, and Open WebUI sends that key automatically. You only provide an OpenAI API key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Neo4j | `neo4j:5.26-community` | Database |
| LightRAG | `ghcr.io/hkuds/lightrag:v1.5.7` | Database |
| openwebui | `ghcr.io/open-webui/open-webui:v0.12.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first start |
| `DATABASE_URL` | Postgres | - | Full connection string over the private network |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first start |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, 32 random letters generated per deploy |
| `NEO4J_AUTH` | Neo4j | - | Initial credentials in user/password format, built from DB_PASSWORD. Do not edit. |
| `DB_PASSWORD` | Neo4j | (secret) | Password for the neo4j user. Generated at deploy time and applied only on first boot. |
| `NEO4J_PLUGINS` | Neo4j | ["apoc"] | Plugins installed at startup. APOC speeds up LightRAG's graph traversal queries. |
| `NEO4J_server_memory_heap_max__size` | Neo4j | 512m | Maximum JVM heap size. Raise for large knowledge graphs (e.g. 1g, 2g). |
| `NEO4J_server_memory_pagecache_size` | Neo4j | 512m | Memory used to cache graph data. Ideally close to the graph's size on disk. |
| `NEO4J_server_memory_heap_initial__size` | Neo4j | 512m | Initial JVM heap size for Neo4j. |
| `HOST` | LightRAG | 0.0.0.0 | Interface the server listens on. Do not change. |
| `PORT` | LightRAG | 9621 | Port for the LightRAG API and Web UI. Must match the public domain's port. |
| `LLM_MODEL` | LightRAG | gpt-5.4-mini | Model used for entity extraction during indexing and for answering queries. |
| `NEO4J_URI` | LightRAG | - | Neo4j Bolt address on the private network. Do not edit. |
| `LLM_BINDING` | LightRAG | openai | LLM provider type. openai works with any OpenAI-compatible API (OpenRouter, Azure OpenAI, vLLM). |
| `WEBUI_TITLE` | LightRAG | LightRAG | Name shown in the Web UI header, login page and browser tab. |
| `TOKEN_SECRET` | LightRAG | (secret) | Secret used to sign login tokens (JWT). Changing it logs everyone out. |
| `AUTH_ACCOUNTS` | LightRAG | - | Web UI accounts as comma-separated user:password pairs, e.g. admin:pass1,alice:pass2 |
| `EMBEDDING_DIM` | LightRAG | 1536 | Vector size of the embedding model. Must match EMBEDDING_MODEL and cannot change after indexing. |
| `POSTGRES_HOST` | LightRAG | - | Postgres host on the private network. Do not edit. |
| `POSTGRES_PORT` | LightRAG | - | Postgres port. Do not edit. |
| `POSTGRES_USER` | LightRAG | (secret) | Postgres user. Do not edit. |
| `ADMIN_PASSWORD` | LightRAG | (secret) | Password for the admin account of the LightRAG Web UI. Copy it from here to sign in. |
| `NEO4J_DATABASE` | LightRAG | neo4j | Neo4j database name. Community Edition supports only neo4j. |
| `NEO4J_PASSWORD` | LightRAG | (secret) | Neo4j password, taken from the Neo4j service. Do not edit. |
| `NEO4J_USERNAME` | LightRAG | (secret) | Neo4j user. Do not edit. |
| `EMBEDDING_MODEL` | LightRAG | text-embedding-3-small | Embedding model. Change it only before uploading your first document. |
| `WHITELIST_PATHS` | LightRAG | /health | Paths reachable without auth. Keep as /health so the /api/* routes that call your LLM are not public. |
| `LIGHTRAG_API_KEY` | LightRAG | (secret) | API key for programmatic access, sent in the X-API-Key header. Open WebUI uses it too. |
| `LLM_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Base URL of the LLM API. Change it to use another OpenAI-compatible provider. |
| `EMBEDDING_BINDING` | LightRAG | openai | Embedding provider type. |
| `POSTGRES_DATABASE` | LightRAG | - | Postgres database name. Do not edit. |
| `POSTGRES_PASSWORD` | LightRAG | (secret) | Postgres password. Do not edit. |
| `LIGHTRAG_KV_STORAGE` | LightRAG | PGKVStorage | Key-value storage (text chunks, LLM cache), stored in Postgres. |
| `LLM_BINDING_API_KEY` | LightRAG | (secret) | Your OpenAI API key. Used for both the LLM and embeddings. |
| `EMBEDDING_BINDING_HOST` | LightRAG | https://api.openai.com/v1 | Base URL of the embedding API. |
| `LIGHTRAG_GRAPH_STORAGE` | LightRAG | Neo4JStorage | Knowledge graph of entities and relationships, stored in Neo4j. |
| `LIGHTRAG_VECTOR_STORAGE` | LightRAG | PGVectorStorage | Vector embeddings, stored in Postgres with pgvector. |
| `EMBEDDING_BINDING_API_KEY` | LightRAG | (secret) | API key for embeddings. Reuses the LLM key by default. |
| `LIGHTRAG_DOC_STATUS_STORAGE` | LightRAG | PGDocStatusStorage | Document processing status, stored in Postgres. |
| `PORT` | openwebui | 8080 | Port for the Open WebUI interface. Must match the public domain's port. |
| `WEBUI_NAME` | openwebui | LightRAG Chat | Name shown in the Open WebUI interface. |
| `DEFAULT_MODELS` | openwebui | lightrag:latest | Model selected by default in new chats. |
| `OLLAMA_BASE_URL` | openwebui | - | LightRAG's Ollama-compatible API on the private network. LightRAG appears as lightrag:latest. Do not edit. |
| `WEBUI_SECRET_KEY` | openwebui | (secret) | Secret used to sign Open WebUI sessions. Generated at deploy time. |
| `ENABLE_OPENAI_API` | openwebui | false | Hides OpenAI models so only LightRAG appears. Set to true to also chat with OpenAI models directly. |
| `OLLAMA_API_CONFIGS` | openwebui | - | Sends LightRAG's API key with every request. Read only on first boot. Do not edit. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/data`
- **Volume:** `/app/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/lightrag-neo4j)
