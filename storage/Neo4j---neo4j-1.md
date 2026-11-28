# Deploy Neo4j on Railway

Graph database with the Cypher query language

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/neo4j-1)

## About

[Neo4j](https://github.com/neo4j/neo4j) is a graph database that stores data as nodes and relationships and is queried with Cypher.

This template runs the official `neo4j:5-community` image with a persistent volume at `/data` and modest memory settings (1 GB heap, 512 MB page cache). The login is `neo4j` with a random password generated into the `NEO4J_AUTH` variable (format `neo4j/`): read it in the Variables tab. The public URL serves the HTTP API on port 7474, for example `POST /db/neo4j/tx/commit` with basic auth. The Bolt protocol is not exposed publicly.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | `neo4j:5-community` | Database |

## Configuration

- **Start command:** `sh -c 'export NEO4J_server_memory_heap_initial__size=512m NEO4J_server_memory_heap_max__size=1g NEO4J_server_memory_pagecache_size=512m; exec /startup/docker-entrypoint.sh neo4j'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/neo4j-1)
