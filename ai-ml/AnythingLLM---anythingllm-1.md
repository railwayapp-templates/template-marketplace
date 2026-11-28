# Deploy AnythingLLM on Railway

All-in-one AI app for chatting with your documents using any LLM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anythingllm-1)

## About

[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) is an all-in-one AI application for chatting with your documents, running agents and building a private knowledge base with any LLM and vector database.

This template runs the official `mintplexlabs/anythingllm:latest` image with a persistent volume at `/app/server/storage`, which holds the database, documents and vector store. It uses the built-in SQLite database and LanceDB vector store, so no extra services are needed. On first visit the setup wizard asks you to pick an LLM provider (enter your own API key there) and optionally set an instance password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AnythingLLM | `mintplexlabs/anythingllm:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/server/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/anythingllm-1)
