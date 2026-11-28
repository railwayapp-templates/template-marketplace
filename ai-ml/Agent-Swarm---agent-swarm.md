# Deploy Agent Swarm on Railway

Self-hosted Agent Swarm: API, agent-fs, TEI, a lead and two coders

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-swarm)

## About

Agent Swarm runs a team of AI coding agents that you direct from a dashboard. A lead agent plans and delegates work, and coder agents execute it in their own workspaces. This template starts the API, a file store, an embedding server, a lead and two coders.

The `api` service holds the task queue, the SQLite database and the dashboard connection, and it is the only service with a public domain. The `agent-fs` service stores files the agents share, and `tei` serves the embeddings that power agent memory. The `lead`, `coder-1` and `coder-2` services run the agents and reach the API over Railway's private network. Each service keeps its data on its own volume.

After the deploy, open `https://app.agent-swarm.dev/setup?apiUrl=https://&amp;apiKey=` once the `api` service is healthy. The domain is on the `api` service's Settings tab, and `API_KEY` is on its Variables tab. Add your Claude, OpenAI or OpenRouter credential on `/setup`. Agents wait until a credential exists.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tei | `ghcr.io/huggingface/text-embeddings-inference:cpu-1.9.4` | Database |
| coder-1 | `ghcr.io/desplega-ai/agent-swarm-worker:latest` | Database |
| coder-2 | `ghcr.io/desplega-ai/agent-swarm-worker:latest` | Database |
| lead | `ghcr.io/desplega-ai/agent-swarm-worker:latest` | Database |
| api | `ghcr.io/desplega-ai/agent-swarm:latest` | Web service |
| agent-fs | `ghcr.io/desplega-ai/agent-fs:0.18.9` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | tei | 80 | Port the embedding server listens on. Leave as is. |
| `HOSTNAME` | tei | 0.0.0.0 | Bind address; the container hostname would break it. Leave as is. |
| `MODEL_ID` | tei | nomic-ai/nomic-embed-text-v1.5 | Embedding model the server loads. Keep it equal to api EMBEDDING_MODEL. |
| `MAX_BATCH_TOKENS` | tei | (secret) | Cap on tokens per batch, tuned to limit RAM. Leave as is. |
| `MAX_CLIENT_BATCH_SIZE` | tei | 256 | Cap on inputs per request. Leave as is. |
| `YOLO` | coder-1 | true | Lets the agent run tools without asking. Leave as is. |
| `API_KEY` | coder-1 | (secret) | Linked from the api service; leave as is. |
| `APP_URL` | coder-1 | https://app.agent-swarm.dev | Dashboard that setup and file links open. Leave as is. |
| `SWARM_URL` | coder-1 | - | Private address of the api service. Leave as is. |
| `AGENT_NAME` | coder-1 | Coder 1 | Name this agent shows in the dashboard. Change it if you like. |
| `AGENT_ROLE` | coder-1 | worker | Agent role: worker executes tasks from the lead. Leave as is. |
| `TEMPLATE_ID` | coder-1 | official/coder | Agent profile this agent starts from. Leave as is. |
| `MCP_BASE_URL` | coder-1 | - | Private address of the api service. Leave as is. |
| `MEMORY_RATERS` | coder-1 | implicit-citation,explicit-self | Memory quality signals to record. Leave as is. |
| `AGENT_FS_API_URL` | coder-1 | - | Private address of the agent-fs service. Leave as is. |
| `HARNESS_PROVIDER` | coder-1 | claude | Agent harness: claude, codex or pi. Add its credential on /setup. |
| `AGENT_FS_LINK_TARGET` | coder-1 | dashboard | Opens agent-fs file links in the dashboard. Leave as is. |
| `MAX_CONCURRENT_TASKS` | coder-1 | 1 | Tasks this agent runs at once. Raise it for more parallel work. |
| `YOLO` | coder-2 | true | Lets the agent run tools without asking. Leave as is. |
| `API_KEY` | coder-2 | (secret) | Linked from the api service; leave as is. |
| `APP_URL` | coder-2 | https://app.agent-swarm.dev | Dashboard that setup and file links open. Leave as is. |
| `SWARM_URL` | coder-2 | - | Private address of the api service. Leave as is. |
| `AGENT_NAME` | coder-2 | Coder 2 | Name this agent shows in the dashboard. Change it if you like. |
| `AGENT_ROLE` | coder-2 | worker | Agent role: worker executes tasks from the lead. Leave as is. |
| `TEMPLATE_ID` | coder-2 | official/coder | Agent profile this agent starts from. Leave as is. |
| `MCP_BASE_URL` | coder-2 | - | Private address of the api service. Leave as is. |
| `MEMORY_RATERS` | coder-2 | implicit-citation,explicit-self | Memory quality signals to record. Leave as is. |
| `AGENT_FS_API_URL` | coder-2 | - | Private address of the agent-fs service. Leave as is. |
| `HARNESS_PROVIDER` | coder-2 | claude | Agent harness: claude, codex or pi. Add its credential on /setup. |
| `AGENT_FS_LINK_TARGET` | coder-2 | dashboard | Opens agent-fs file links in the dashboard. Leave as is. |
| `MAX_CONCURRENT_TASKS` | coder-2 | 1 | Tasks this agent runs at once. Raise it for more parallel work. |
| `YOLO` | lead | true | Lets the agent run tools without asking. Leave as is. |
| `API_KEY` | lead | (secret) | Linked from the api service; leave as is. |
| `APP_URL` | lead | https://app.agent-swarm.dev | Dashboard that setup and file links open. Leave as is. |
| `SWARM_URL` | lead | - | Private address of the api service. Leave as is. |
| `AGENT_NAME` | lead | Lead | Name this agent shows in the dashboard. Change it if you like. |
| `AGENT_ROLE` | lead | lead | Agent role: lead plans and delegates work. Leave as is. |
| `TEMPLATE_ID` | lead | official/lead | Agent profile this agent starts from. Leave as is. |
| `MCP_BASE_URL` | lead | - | Private address of the api service. Leave as is. |
| `MEMORY_RATERS` | lead | implicit-citation,explicit-self | Memory quality signals to record. Leave as is. |
| `AGENT_FS_API_URL` | lead | - | Private address of the agent-fs service. Leave as is. |
| `HARNESS_PROVIDER` | lead | claude | Agent harness: claude, codex or pi. Add its credential on /setup. |
| `AGENT_FS_LINK_TARGET` | lead | dashboard | Opens agent-fs file links in the dashboard. Leave as is. |
| `MAX_CONCURRENT_TASKS` | lead | 2 | Tasks this agent runs at once. Raise it for more parallel work. |
| `PORT` | api | 3013 | HTTP port the API listens on. Leave as is. |
| `API_KEY` | api | (secret) | Swarm API key, generated on deploy. Paste it on /setup. |
| `APP_URL` | api | https://app.agent-swarm.dev | Dashboard that setup and file links open. Leave as is. |
| `COMB_ENABLED` | api | true | Turns on the Comb review space in the dashboard. Leave as is. |
| `MCP_BASE_URL` | api | http://localhost:3013 | API address inside its own container. Leave as is. |
| `MEMORY_RATERS` | api | implicit-citation,explicit-self | Memory quality signals to record. Leave as is. |
| `AGENT_FS_PROXY` | api | true | Serves agent-fs through the API public domain. Leave as is. |
| `EMBEDDING_MODEL` | api | nomic-ai/nomic-embed-text-v1.5 | Embedding model served by the tei service. Leave as is. |
| `AGENT_FS_API_URL` | api | - | Private address of the agent-fs service. Leave as is. |
| `EMBEDDING_API_KEY` | api | (secret) | Placeholder key for tei, which needs none. Leave as is. |
| `PUBLIC_MCP_BASE_URL` | api | - | Public URL of this api service, from its Railway domain. Leave as is. |
| `AGENT_FS_LINK_TARGET` | api | dashboard | Opens agent-fs file links in the dashboard. Leave as is. |
| `MEMORY_HYBRID_SEARCH` | api | 1 | Combines keyword and vector memory search. Leave as is. |
| `MEMORY_DEMOTION_FLOOR` | api | 1.0 | Memory demotion strength; 1.0 means none. Leave as is. |
| `EMBEDDING_API_BASE_URL` | api | - | Private address of the tei embedding service. Leave as is. |
| `EMBEDDING_QUERY_PREFIX` | api | search_query:  | Text added before search queries for the model. Keep the trailing space. |
| `MEMORY_GRAPH_EXPANSION` | api | 1 | Turns on graph-based expansion of memory search. Leave as is. |
| `EMBEDDING_DOCUMENT_PREFIX` | api | search_document:  | Text added before stored documents for the model. Keep the trailing space. |
| `HOST` | agent-fs | 0.0.0.0 | Address the file server listens on. Leave as is. |
| `PORT` | agent-fs | 7433 | Port the file server listens on. Leave as is. |
| `SERVER_HOST` | agent-fs | 0.0.0.0 | Server bind address. Leave as is. |
| `SERVER_PORT` | agent-fs | 7433 | Server port. Leave as is. |
| `AGENT_FS_HOME` | agent-fs | /data | Folder on the volume where agent-fs keeps its data. Leave as is. |
| `AGENT_FS_APP_URL` | agent-fs | https://app.agent-swarm.dev | Dashboard that agent-fs links open. Leave as is. |
| `EMBEDDING_PROVIDER` | agent-fs | local | Embedding provider for agent-fs search; local needs no key. Leave as is. |
| `AGENT_FS_LOCAL_ROOT` | agent-fs | /data/storage | Folder where agent-fs stores files on its volume. Leave as is. |
| `AGENT_FS_PUBLIC_URL` | agent-fs | - | Public URL of agent-fs, served through the api domain. Leave as is. |
| `AGENT_FS_STORAGE_PROVIDER` | agent-fs | local | Where agent-fs stores files; local uses the volume. Leave as is. |

## Configuration

- **Volume:** `/data`
- **Volume:** `/workspace/personal`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agent-swarm)
