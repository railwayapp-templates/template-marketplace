# Deploy Spring AI RAG Starter on Railway

Ask questions about your PDFs and docs. Java, Spring AI and pgvector.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/spring-ai-rag-starter)

## About

Spring AI RAG Starter is a ready-to-run Java service for asking questions about your own documents. Upload PDFs, text or Markdown files, then search them in plain English from a built-in web page or a REST API. It is built on Spring Boot 4, Spring AI 2 and Postgres with pgvector.

The template deploys two services: the API, built from source with a Dockerfile, and a pgvector database with a persistent volume, connected over Railway's private network. The embedding model is bundled inside the app, so search works without any outside AI service or API key. Each deployment generates its own access key (APP_API_KEY in the API service's Variables tab) that protects every endpoint. Give the API at least 1 GB of memory. For written answers with citations, set AI_CHAT=openai and add your OPENAI_API_KEY.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgvector | `pgvector/pgvector:pg18` | Database |
| API | [Morpheous7/Spring-AI-RAG-Starter](https://github.com/Morpheous7/Spring-AI-RAG-Starter) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | pgvector | railway | Name of the database created on first start. |
| `DATABASE_URL` | pgvector | - | Private connection URL used by the API service. |
| `POSTGRES_USER` | pgvector | (secret) | Database user created on first start. |
| `PGHOST_PRIVATE` | pgvector | - | Database host on Railway’s private network. |
| `PGPORT_PRIVATE` | pgvector | 5432 | Database port on the private network. |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Database password, generated for you. |
| `DATABASE_URL_PRIVATE` | pgvector | - | Private connection URL used by the API service. |
| `AI_CHAT` | API | none | Set to “openai” to turn on written answers with citations (also set OPENAI_API_KEY). “none” = search only, no AI key needed. |
| `APP_API_KEY` | API | (secret) | Access key for the API and question page. Generated for you; send it as the X-API-Key header or paste it into the page. |
| `SEED_SAMPLE` | API | true | 	Load a short sample document on first start so search works right away. “true” or “false”. |
| `DATABASE_URL` | API | - | Connection to the pgvector database over Railway’s private network. Leave as is. |

## Configuration

- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/actuator/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Java, HTML, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/spring-ai-rag-starter)
