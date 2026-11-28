# Deploy Weaviate on Railway

Vector database with hybrid search and an API key-protected API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/weaviate-1)

## About

[Weaviate](https://github.com/weaviate/weaviate) is an open-source vector database with built-in hybrid search, filtering and a GraphQL and REST API, used for semantic search and RAG.

This template runs the official `cr.weaviate.io/semitechnologies/weaviate` image with a persistent volume at `/data`, so collections and vectors survive redeploys. Anonymous access is off: a random API key is generated at deploy time and stored in the service variable `AUTHENTICATION_APIKEY_ALLOWED_KEYS`. Open the service Variables tab to read it, then send it as `Authorization: Bearer ` with every request. The REST and GraphQL API is served on the public URL (for example `/v1/schema`). Weaviate's gRPC port (50051) is not exposed publicly because Railway's public domain is HTTP only; gRPC-based client features work from other Railway services over the private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Weaviate | `semitechnologies/weaviate:1.36.0` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/weaviate-1)
