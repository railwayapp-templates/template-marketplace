# Deploy Cognee AI Memory Platform with MCP on Railway

Cognee 1.6.11 API, MCP over Streamable HTTP, and Postgres + pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cognee-ai-memory-p-1)

## About

Cognee AI Memory Platform with MCP combines a Cognee backend, durable Postgres + pgvector storage,
and an MCP service so AI tools can store, structure, and retrieve memory across sessions. The template
runs API 1.6.11 with MCP `main-c78a56f`, OpenRouter-backed models and Streamable HTTP. The MCP
endpoint is the only public URL, and every MCP request must carry the header
`Authorization: Bearer YOUR-MCP-TOKEN`; the token is `MCP_AUTH_TOKEN`, generated for each deployment
on the `cognee-mcp` service. The backend API has no public domain and is reached only over Railway's
private network.

Hosting this template deploys three connected services: `cognee-api` as the backend, `cognee-mcp`
as the MCP layer, and PostgreSQL as the shared relational, graph, and vector store. Inside the MCP
container, Caddy is the only public listener and rejects any request without the bearer token with
401; the MCP server itself listens on loopback. The MCP service reaches the backend over private
networking. The single-user stack supports ingestion, Cognify, search and MCP access; supply an
OpenRouter API key, which embeddings reuse unless `EMBEDDING_API_KEY` is set separately.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cognee-mcp | [RockinPaul/cognee_railway_template](https://github.com/RockinPaul/cognee_railway_template) (branch: main) | Web service |
| cognee-api | [RockinPaul/cognee_railway_template](https://github.com/RockinPaul/cognee_railway_template) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | cognee-mcp | 8080 | Port the MCP server listens on. Must match the public networking target port (8080). |
| `API_URL` | cognee-mcp | - | Internal Cognee backend URL used by the MCP service in API mode |
| `MCP_AUTH_TOKEN` | cognee-mcp | (secret) | Bearer token every MCP client must send as the header 'Authorization: Bearer TOKEN'. Generated per deployment; the MCP server refuses to start if it is empty or shorter than 32 characters (A-Z, a-z, 0-9, _ and - only). |
| `TRANSPORT_MODE` | cognee-mcp | http | Cognee MCP transport for remote clients. In production API mode, exposes the server at /mcp. |
| `MCP_DISABLE_DNS_REBINDING_PROTECTION` | cognee-mcp | true | Required on Railway, whose healthcheck probes from an internal address. |
| `ENV` | cognee-api | prod | Application environment label used by the backend service |
| `PORT` | cognee-api | 8080 | Port for the backend API service |
| `DB_HOST` | cognee-api | - | Private Railway hostname for the relational Postgres connection |
| `DB_NAME` | cognee-api | - | Database name used by Cognee relational storage |
| `DB_PORT` | cognee-api | - | Port for the relational Postgres connection |
| `LLM_MODEL` | cognee-api | openrouter/openai/gpt-4o-mini | Reliable default OpenRouter model for Cognify extraction, summarization, and responses. Gemma can still be used as an advanced override. |
| `DB_PASSWORD` | cognee-api | (secret) | Password for the relational Postgres connection |
| `DB_PROVIDER` | cognee-api | postgres | Database provider |
| `DB_USERNAME` | cognee-api | (secret) | Username for the relational Postgres connection |
| `LLM_API_KEY` | cognee-api | (secret) | Your OpenRouter API key. Cognee uses it for the OpenRouter LLM and, by default, for embeddings too. |
| `LLM_ENDPOINT` | cognee-api | https://openrouter.ai/api/v1 | OpenRouter OpenAI-compatible API base URL for chat/completions |
| `LLM_PROVIDER` | cognee-api | custom | Cognee LLM provider for OpenRouter's OpenAI-compatible API |
| `VECTOR_DB_URL` | cognee-api | - | Connection URL for pgvector-backed vector storage |
| `VECTOR_DB_HOST` | cognee-api | - | Private Railway hostname for the pgvector connection |
| `VECTOR_DB_NAME` | cognee-api | - | Postgres database for pgvector storage. Same database as DB_NAME. |
| `VECTOR_DB_PORT` | cognee-api | - | Port for the pgvector connection |
| `EMBEDDING_MODEL` | cognee-api | openrouter/openai/text-embedding-3-large | OpenRouter embedding model. 3072 dimensions. Changing it later invalidates stored vectors. |
| `EMBEDDING_API_KEY` | cognee-api | (secret) | OpenRouter key for embeddings. Defaults to your LLM key; override only if you use a separate key. |
| `EMBEDDING_ENDPOINT` | cognee-api | https://openrouter.ai/api/v1 | OpenRouter OpenAI-compatible API base URL for embeddings |
| `EMBEDDING_PROVIDER` | cognee-api | litellm | Embedding provider for semantic indexing |
| `GRAPH_DATABASE_URL` | cognee-api | - | Postgres connection string for graph persistence in single-user mode |
| `VECTOR_DB_PASSWORD` | cognee-api | (secret) | Password for the pgvector connection |
| `VECTOR_DB_PROVIDER` | cognee-api | pgvector | Vector database provider |
| `VECTOR_DB_USERNAME` | cognee-api | (secret) | Username for the pgvector connection |
| `GRAPH_DATABASE_HOST` | cognee-api | - | Private Railway hostname for the graph Postgres connection |
| `GRAPH_DATABASE_NAME` | cognee-api | - | Postgres database for graph storage. Same database as DB_NAME. |
| `GRAPH_DATABASE_PORT` | cognee-api | - | Port for graph persistence in Postgres |
| `LLM_INSTRUCTOR_MODE` | cognee-api | json_schema_mode | Structured-output mode for the OpenRouter-backed LLM adapter |
| `CORS_ALLOWED_ORIGINS` | cognee-api | * | Comma-separated allowed CORS origins |
| `EMBEDDING_DIMENSIONS` | cognee-api | 3072 | Embedding vector dimensions for Gemini Embedding 2 Preview |
| `REQUIRE_AUTHENTICATION` | cognee-api | false | Disable API auth for a single-user MCP-backed deployment |
| `GRAPH_DATABASE_PASSWORD` | cognee-api | (secret) | Password for the graph Postgres connection |
| `GRAPH_DATABASE_PROVIDER` | cognee-api | postgres | Graph database provider for single-user deployments |
| `GRAPH_DATABASE_USERNAME` | cognee-api | (secret) | Username for the graph Postgres connection |
| `ENABLE_BACKEND_ACCESS_CONTROL` | cognee-api | false | Disable multi-user dataset isolation for a simpler single-user memory deployment |
| `VECTOR_DATASET_DATABASE_HANDLER` | cognee-api | pgvector | Dataset handler aligned with the pgvector backend |
| `POSTGRES_DB` | Postgres | railway | Database name initialized by the Postgres service on first boot. |
| `DATABASE_URL` | Postgres | - | Private/internal PostgreSQL connection URL for service-to-service traffic inside Railway. |
| `POSTGRES_USER` | Postgres | (secret) | Primary PostgreSQL user created during service initialization. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Initial password for the PostgreSQL user, typically generated as a Railway secret. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public PostgreSQL connection URL using Railway's TCP proxy, intended for access from outside Railway. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/cognee-ai-memory-p-1)
