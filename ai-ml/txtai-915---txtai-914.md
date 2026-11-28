# Deploy txtai 9.15 on Railway

txtai embeddings database: semantic search, graph, RAG and MCP API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/txtai-914)

## About

txtai is an open-source, all-in-one embeddings database from NeuML. One service holds a vector index, a SQLite content store and a semantic graph that links similar documents. On top of it you get semantic search, graph queries, retrieval augmented generation (RAG) with any LLM, and an MCP server for AI agents, all behind one REST API.

This template runs the official `neuml/txtai-cpu` image, pinned to 9.15.0, as a single service with a volume. The index, the content database, the graph and the downloaded embedding model all live on the volume at `/data`, so restarts and redeploys keep your data. Every API route and the MCP endpoint need a generated bearer token: upstream ships the API without a token, and this template turns it on. Embeddings run on CPU inside the service (default `all-MiniLM-L6-v2`), so indexing and search need no API key at all. Add an OpenAI key (or any LiteLLM provider) only if you want `/rag` answers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| txtai | `neuml/txtai-cpu:9.15.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port the API listens on |
| `CONFIG` | - | txtai YAML configuration (index path, embeddings, graph, RAG, MCP). References EMBEDDINGS_MODEL and LLM_MODEL |
| `HF_HOME` | /data/hf | Model cache on the volume, so models are downloaded once |
| `API_TOKEN` | (secret) | Bearer token for every API route and the MCP endpoint (generated). Send it as Authorization: Bearer <API_TOKEN> |
| `LLM_MODEL` | openai/gpt-5.4-mini | LiteLLM model for /rag answers, e.g. openai/gpt-5.4-mini, anthropic/claude-haiku-4-5, openrouter/<model>. Set the matching provider key variable |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key for /rag answers. Search, the graph and indexing work without any key |
| `EMBEDDINGS_MODEL` | sentence-transformers/all-MiniLM-L6-v2 | Hugging Face sentence-transformers model that embeds documents, run on CPU inside the service. Choose before indexing: a new model means re-indexing |
| `HF_HUB_DISABLE_TELEMETRY` | 1 | Turn off Hugging Face Hub telemetry |

## Configuration

- **Start command:** `python -c "import hashlib,os,socket;os.environ['TOKEN']=hashlib.sha256(os.environ['API_TOKEN'].encode()).hexdigest();s=socket.socket(socket.AF_INET6,socket.SOCK_STREAM);s.setsockopt(socket.SOL_SOCKET,socket.SO_REUSEADDR,1);s.setsockopt(socket.IPPROTO_IPV6,socket.IPV6_V6ONLY,0);s.bind(('::',int(os.environ.get('PORT','8000'))));s.set_inheritable(True);os.execvp('uvicorn',['uvicorn','--fd',str(s.fileno()),'--proxy-headers','--forwarded-allow-ips','*','txtai.api:app'])"`
- **Healthcheck:** `/openapi.json`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/txtai-914)
