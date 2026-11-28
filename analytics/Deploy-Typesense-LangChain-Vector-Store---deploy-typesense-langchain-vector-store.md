# Deploy Deploy Typesense LangChain Vector Store on Railway

LangChain vector store and retriever on Typesense

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-langchain-vector-store)

## About

This template runs Typesense 30 behind Caddy on Railway and plugs it into LangChain as a vector store and retriever, giving RAG apps typo-tolerant keyword search plus HNSW vectors from one engine. Aimed at teams moving a RAG app off Pinecone.

Your vectors, metadata, and API keys live in a Railway volume you control, not a vendor's index.

Railway handles TLS, domains, volume mounts, and restarts. You wire the LangChain side: an embeddings object, a collection sized to its dimension, and scoped keys issued from /keys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| typesense-railway | [Shinyduo/typesense-railway](https://github.com/Shinyduo/typesense-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | PORT |
| `TYPESENSE_URL` | - | TYPESENSE_URL |
| `TYPESENSE_API_KEY` | (secret) | TYPESENSE_API_KEY |
| `TYPESENSE_DATA_DIR` | - | TYPESENSE_DATA_DIR |
| `TYPESENSE_PUBLIC_URL` | - | TYPESENSE_PUBLIC_URL |
| `TYPESENSE_THREAD_POOL_SIZE` | 64 | TYPESENSE_THREAD_POOL_SIZE |
| `TYPESENSE_NUM_COLLECTIONS_PARALLEL_LOAD` | 32 | TYPESENSE_NUM_COLLECTIONS_PARALLEL_LOAD |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/deploy-typesense-langchain-vector-store)
