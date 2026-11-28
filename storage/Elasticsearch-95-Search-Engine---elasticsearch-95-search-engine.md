# Deploy Elasticsearch 9.5 Search Engine on Railway

Elasticsearch 9.5 search and analytics engine, security and login on.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/elasticsearch-95-search-engine)

## About

Elasticsearch is the distributed search and analytics engine behind the Elastic Stack: full-text search, vector and hybrid search, log and metrics analytics, and aggregations over large data sets through a REST API. This template runs Elasticsearch 9.5 as a secured single node with a generated `elastic` password; Kibana can be added from the same repo.

Elasticsearch is a JVM service that needs a persistent data volume, a heap sized for its container, and real authentication before it is reachable from the internet. This community template builds the official Elastic images (pinned by digest) with small start scripts that fix the volume ownership, size the heap from the service's memory limit, run single-node without the production bootstrap checks Railway hosts cannot satisfy, and apply the `elastic` password from the service variables on every start. Unauthenticated requests can only read cluster health (used by Railway's healthcheck); everything else asks for a login.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Elasticsearch | [baranberkay96/elasticsearch-railway](https://github.com/baranberkay96/elasticsearch-railway) (branch: main) (root: /services/elasticsearch) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9200 | HTTP port (REST API, public domain and healthcheck). |
| `ELASTIC_PASSWORD` | (secret) | Password of the elastic superuser (12+ chars), re-applied at every start. |
| `ELASTIC_USERNAME` | (secret) | Superuser name (fixed by Elasticsearch); log in to Kibana and the API with it. |
| `ELASTICSEARCH_URL` | - | URL for other Railway services: reference ${{Elasticsearch.ELASTICSEARCH_URL}}. |
| `ELASTICSEARCH_HEAP_MB` | - | JVM heap in MB. Empty = 40% of the service's memory limit (256-1024). |
| `ELASTICSEARCH_PUBLIC_URL` | - | Public HTTPS URL of the REST API (login required). |

## Configuration

- **Healthcheck:** `/_cluster/health?wait_for_status=yellow&timeout=5s`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/share/elasticsearch/data`

**Category:** Storage · **Tags:** elasticsearch, search, search-engine, full-text-search, logs · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/elasticsearch-95-search-engine)
