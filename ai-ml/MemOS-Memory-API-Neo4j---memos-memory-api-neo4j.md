# Deploy MemOS Memory API + Neo4j on Railway

MemOS memory OS for LLM agents: REST API, Neo4j graph, Qdrant, auth gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/memos-memory-api-neo4j)

## About

MemOS is an open source memory operating system for LLM agents by MemTensor. Your agents write conversations and documents through a REST API, and MemOS turns them into a searchable memory graph with vector recall, per user memory cubes, a background scheduler and a memory aware chat endpoint.

This template runs the official MemOS server (release v2.0.36) with the same layout as the upstream docker compose: the MemOS API, Neo4j Community for the memory graph and Qdrant for embeddings. MemOS publishes no container image, so the API is built from the pinned upstream release tarball. The MemOS API has no authentication of its own, so it stays on Railway's private network and a small Caddy gateway is the only public service. Every request needs a generated bearer token. Neo4j and Qdrant are private too, each with a generated password or API key and its own volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | `neo4j:5.26.35-community` | Database |
| MemOS Gateway | `caddy:2.11.9-alpine` | Web service |
| MemOS API | [protemplate/memos-railway](https://github.com/protemplate/memos-railway) (branch: main) | Database |
| Qdrant | `qdrant/qdrant:v1.16.3` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Neo4j | 7474 | Neo4j HTTP connector port; Railway's healthcheck probes GET / on $PORT (unauthenticated discovery endpoint). Bolt stays on 7687. |
| `NEO4J_AUTH` | Neo4j | - | Initial credentials in the image's user/password format. |
| `GRAPH_DB_USER` | Neo4j | (secret) | Admin username. The image only accepts neo4j in NEO4J_AUTH. Named without the NEO4J_ prefix: the Neo4j entrypoint turns every NEO4J_* variable into a config setting and refuses to start on unknown ones. |
| `GRAPH_DB_PASSWORD` | Neo4j | (secret) | Generated admin password. Applied only on the first start of an empty volume; change it later with ALTER USER, not by editing this variable. |
| `NEO4J_server_memory_heap_max__size` | Neo4j | 512m | JVM heap max. Raise together with the page cache as the memory graph grows. |
| `NEO4J_server_memory_pagecache_size` | Neo4j | 256m | Page cache for graph data. Keep heap + page cache below the service memory limit. |
| `NEO4J_server_default__listen__address` | Neo4j | :: | Bind Bolt and HTTP on :: (dual stack) for Railway private networking. |
| `NEO4J_server_memory_heap_initial__size` | Neo4j | 512m | JVM heap initial size. |
| `PORT` | MemOS Gateway | 8080 | Port the gateway listens on (public domain target port). |
| `UPSTREAM` | MemOS Gateway | - | Private address of the MemOS API service (port included). |
| `MEMOS_API_TOKEN` | MemOS Gateway | (secret) | Bearer token every request must send as 'Authorization: Bearer <token>'. MemOS itself has no authentication, so this gateway is the only thing protecting your memories. Generated on deploy; at least 24 characters of A-Z a-z 0-9 _ -. |
| `PORT` | MemOS API | 8000 | Listen port for the MemOS REST API (uvicorn binds 0.0.0.0 on $PORT). Railway's healthcheck probes $PORT, and the gateway proxies to this port. |
| `NEO4J_URI` | MemOS API | - | Private Bolt URL of the Neo4j service (port included). |
| `NEO4J_USER` | MemOS API | (secret) | Neo4j user. |
| `QDRANT_URL` | MemOS API | - | Private URL of the Qdrant service (port included). MemOS only sends QDRANT_API_KEY when QDRANT_URL is set. |
| `HF_ENDPOINT` | MemOS API | https://huggingface.co | Hugging Face endpoint for the gpt2 tokenizer download at boot. Upstream defaults to hf-mirror.com. |
| `NEO4J_BACKEND` | MemOS API | neo4j-community | Graph store backend. neo4j-community stores the memory graph in Neo4j and vectors in Qdrant (the official docker compose layout). |
| `NEO4J_DB_NAME` | MemOS API | neo4j | Neo4j database. Community edition has a single database named neo4j. |
| `MEMRADER_MODEL` | MemOS API | gpt-4o-mini | LLM used by the memory reader to extract structured memories (upstream spells the prefix MEMRADER). |
| `MOS_CHAT_MODEL` | MemOS API | gpt-4o-mini | Main LLM used by MemOS for memory processing and as the default chat model. |
| `NEO4J_PASSWORD` | MemOS API | (secret) | Neo4j password, generated on the Neo4j service. |
| `OPENAI_API_KEY` | MemOS API | (secret) | Required. Key for an OpenAI compatible API. MemOS uses it for embeddings (every memory write and search) and for the memory reader, scheduler and chat LLMs. Any OpenAI compatible provider works if you also change OPENAI_API_BASE and the model names. |
| `QDRANT_API_KEY` | MemOS API | (secret) | Qdrant API key, generated on the Qdrant service. |
| `CHAT_MODEL_LIST` | MemOS API | - | JSON list of chat models for the chat API. Each entry maps support_models names to one OpenAI compatible backend. |
| `ENABLE_CHAT_API` | MemOS API | true | Enables /product/chat/* endpoints using CHAT_MODEL_LIST. |
| `ENABLE_INTERNET` | MemOS API | false | Internet retrieval during search (needs a Bocha/Google/Bing key). Off by default. |
| `MEMOS_BASE_PATH` | MemOS API | /data | Where MemOS keeps its local SQLite user and cube registry (.memos/memos_users.db). On the /data volume so cubes created with /product/create_cube survive redeploys. |
| `OPENAI_API_BASE` | MemOS API | https://api.openai.com/v1 | Base URL of the OpenAI compatible API used for chat, memory extraction and embeddings. |
| `MEMRADER_API_KEY` | MemOS API | (secret) | Memory reader API key. Defaults to OPENAI_API_KEY. |
| `MEMRADER_API_BASE` | MemOS API | - | Memory reader API base URL. Defaults to OPENAI_API_BASE. |
| `MOS_EMBEDDER_MODEL` | MemOS API | text-embedding-3-small | Embedding model name. Must produce EMBEDDING_DIMENSION dimensional vectors. |
| `EMBEDDING_DIMENSION` | MemOS API | 1536 | Vector size of the embedding model (1536 for text-embedding-3-small). The Qdrant collection is created with this size on first boot; changing it later needs a fresh Qdrant collection. |
| `MOS_NEO4J_SHARED_DB` | MemOS API | false | Upstream default. Users and cubes are separated by a user_name property inside the single database. |
| `MOS_EMBEDDER_API_KEY` | MemOS API | (secret) | Embedding API key. Defaults to OPENAI_API_KEY. |
| `MOS_EMBEDDER_BACKEND` | MemOS API | universal_api | Embedding backend: universal_api (any OpenAI compatible /embeddings endpoint) or ollama. |
| `MOS_RERANKER_BACKEND` | MemOS API | cosine_local | Reranker for search results. cosine_local runs in process; http_bge needs an external BGE reranker (MOS_RERANKER_URL). |
| `MOS_EMBEDDER_API_BASE` | MemOS API | - | Embedding API base URL. Defaults to OPENAI_API_BASE. |
| `MOS_EMBEDDER_PROVIDER` | MemOS API | openai | Client used by the universal_api embedder. |
| `ENABLE_PREFERENCE_MEMORY` | MemOS API | false | Preference memory needs Milvus, which this template does not include. Keep false. |
| `MEMSCHEDULER_USE_REDIS_QUEUE` | MemOS API | false | Upstream default. The scheduler uses an in process queue; set true and add Redis (REDIS_HOST etc.) to use Redis streams. |
| `MOS_FEEDBACK_RERANKER_BACKEND` | MemOS API | cosine_local | Reranker used by the feedback API. Upstream defaults to http_bge on localhost, which does not exist here. |
| `PORT` | Qdrant | 6333 | Port Railway's healthcheck probes. Must equal QDRANT__SERVICE__HTTP_PORT. |
| `QDRANT__SERVICE__HOST` | Qdrant | :: | Bind on :: (dual stack) so Railway's healthcheck and private networking both reach Qdrant. |
| `QDRANT__SERVICE__API_KEY` | Qdrant | (secret) | API key required on every Qdrant request except the health endpoints. MemOS reads it through QDRANT_API_KEY. |
| `QDRANT__SERVICE__HTTP_PORT` | Qdrant | 6333 | Qdrant REST port. |
| `QDRANT__TELEMETRY_DISABLED` | Qdrant | true | Disable anonymous usage telemetry. |
| `QDRANT__STORAGE__STORAGE_PATH` | Qdrant | /qdrant/storage | Collections and indexes, on the volume. |

## Configuration

- **Healthcheck:** `/`
- **Volume:** `/data`
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7TUVNT1NfQVBJX1RPS0VOOj9NRU1PU19BUElfVE9LRU4gaXMgcmVxdWlyZWR9Igo6ICIke1VQU1RSRUFNOj9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCmNhc2UgIiRNRU1PU19BUElfVE9LRU4iIGluICpbIUEtWmEtejAtOV8tXSopIGVjaG8gIk1FTU9TX0FQSV9UT0tFTiBtYXkgb25seSBjb250YWluIEEtWiBhLXogMC05IF8gLSI7IGV4aXQgMTs7IGVzYWMKWyAiJHsjTUVNT1NfQVBJX1RPS0VOfSIgLWdlIDI0IF0gfHwgeyBlY2hvICJNRU1PU19BUElfVE9LRU4gbXVzdCBiZSBhdCBsZWFzdCAyNCBjaGFyYWN0ZXJzIjsgZXhpdCAxOyB9CmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8J0NBRERZJwp7CglhdXRvX2h0dHBzIG9mZgoJYWRtaW4gb2ZmCglzZXJ2ZXJzIHsKCQlwcm90b2NvbHMgaDEgaDJjCgl9Cn0KOnskUE9SVH0gewoJaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7CgkJcmVzcG9uZCAib2siIDIwMAoJfQoJQGF1dGhvcml6ZWQgaGVhZGVyIEF1dGhvcml6YXRpb24gIkJlYXJlciB7JE1FTU9TX0FQSV9UT0tFTn0iCgloYW5kbGUgQGF1dGhvcml6ZWQgewoJCXJldmVyc2VfcHJveHkgeyRVUFNUUkVBTX0gewoJCQlmbHVzaF9pbnRlcnZhbCAtMQoJCX0KCX0KCWhhbmRsZSB7CgkJaGVhZGVyIFdXVy1BdXRoZW50aWNhdGUgIkJlYXJlciIKCQlyZXNwb25kICJVbmF1dGhvcml6ZWQiIDQwMQoJfQp9CkNBRERZCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUK | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Healthcheck:** `/healthz`
- **Volume:** `/qdrant/storage`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/memos-memory-api-neo4j)
