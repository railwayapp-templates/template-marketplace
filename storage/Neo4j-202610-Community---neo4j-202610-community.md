# Deploy Neo4j 2026.10 Community on Railway

Neo4j graph database with APOC, Browser, Bolt TCP proxy and a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/neo4j-202610-community)

## About

Neo4j is the most widely used graph database. You store data as nodes and relationships and query it with Cypher. It is used for knowledge graphs, GraphRAG and AI agent memory, recommendations, fraud detection and network analysis. This template runs Neo4j Community 2026.10 with APOC, Neo4j Browser over HTTPS, and Bolt for your drivers.

A Neo4j server needs a persistent volume, a password, and memory limits. Without explicit limits, the JVM sizes its heap and page cache from the container limit, not from your data. Drivers need a Bolt port they can reach, and Neo4j Browser needs a connection that works over HTTPS. Many Neo4j templates still run with `NEO4J_AUTH=none`, use the `latest` tag, or expose Browser with no working connection.

This template runs the official `neo4j:2026.10.1-community` image with a volume at `/data`, a generated password, the APOC core plugin, and a heap and page cache sized for the Hobby plan. Neo4j Browser and the HTTP Query API are on the public HTTPS domain, and both ask for the password. Drivers connect over Railway's private network, or from outside through a password-protected TCP proxy. Railway's TCP proxy forwards raw TCP without encryption, so the template creates a self-signed certificate on the first start and requires TLS on Bolt.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Neo4j | `neo4j:2026.10.1-community` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7474 | Port of Neo4j Browser and the HTTP API; Railway's healthcheck uses it |
| `DB_USER` | (secret) | Database user. Neo4j Community has one admin user, neo4j. Reference it as ${{Neo4j.DB_USER}} |
| `BOLT_URL` | - | Bolt address for services in this Railway project (private network, TLS with the self-signed certificate, so the scheme is bolt+ssc). Reference it as ${{Neo4j.BOLT_URL}} |
| `HTTP_URL` | - | HTTP API (Query API at /db/neo4j/query/v2) for services in this Railway project. Reference it as ${{Neo4j.HTTP_URL}} |
| `NEO4J_AUTH` | - | Initial credentials in user/password form, read by the image on the first start only |
| `BROWSER_URL` | - | Neo4j Browser link with the connection form filled in (https protocol, port 443). Open it and enter DB_PASSWORD |
| `DB_PASSWORD` | (secret) | Password of the neo4j user (generated, letters and digits). Set on the first start only; change it later with ALTER USER in Cypher, then update this value |
| `NEO4J_PLUGINS` | ["apoc"] | Plugins loaded at start. APOC core ships inside the image, so nothing is downloaded |
| `BOLT_PUBLIC_URL` | - | Bolt address for drivers outside Railway (TCP proxy, TLS with a self-signed certificate, password-protected). Use bolt+ssc:// or neo4j+ssc:// |
| `NEO4J_server_bolt_tls__level` | REQUIRED | Bolt encryption: REQUIRED refuses plaintext Bolt, so the TCP proxy and the private network both use TLS (bolt+ssc://). OPTIONAL also accepts plaintext |
| `NEO4J_dbms_ssl_policy_bolt_enabled` | true | Turn on the Bolt TLS policy. The start command creates a self-signed certificate on the volume on the first start |
| `NEO4J_server_memory_heap_max__size` | 512m | JVM heap limit. 512m fits Hobby; raise it with more data or heavier queries |
| `NEO4J_server_memory_pagecache_size` | 256m | Page cache for graph data and indexes. Ideally about the size of your store on disk |
| `NEO4J_server_default__listen__address` | :: | Listen on IPv6 and IPv4, so Railway's private network (IPv6) reaches Bolt and HTTP |
| `NEO4J_server_memory_heap_initial__size` | 512m | JVM heap at start. Keep it equal to the max size |
| `NEO4J_dbms_ssl_policy_bolt_client__auth` | NONE | Clients don't need certificates; they log in with the password |
| `NEO4J_dbms_ssl_policy_bolt_base__directory` | /data/certificates/bolt | Folder with private.key and public.crt for Bolt TLS, on the volume so the certificate survives redeploys. Replace the files with your own to use a trusted certificate |

## Configuration

- **Start command:** `/bin/bash -c 'D=/data/certificates/bolt; if [ ! -s $D/private.key ] || [ ! -s $D/public.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-neo4j}; mkdir -p $D && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-localhost}" -keyout $D/private.key -out $D/public.crt 2>/dev/null && echo "Bolt TLS: generated a self-signed certificate for $H"; fi; chown -R neo4j:neo4j /data/certificates 2>/dev/null; chmod 600 $D/private.key; echo "Bolt TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $D/public.crt)"; exec tini -g -- /startup/docker-entrypoint.sh neo4j'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7687
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/neo4j-202610-community)
