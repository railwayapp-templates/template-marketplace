# Deploy Typesense Rails on Railway

Instant search for Rails models with the typesense-rails gem

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-for-ruby-on-rails)

## About

Got a Rails app where search is just a slow LIKE query? It's aimed at Rails developers who want typo-tolerant search without a SaaS bill.

Typesense Rails is the official typesense-rails gem, a Ruby on Rails integration for the Typesense search engine that works with ActiveRecord, Sequel and Mongoid models.

This Railway template runs a Typesense 30 image behind a small Caddy proxy on PORT 8080, forwarding to Typesense on 127.0.0.1:8118.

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

[View on Railway →](https://railway.com/deploy/deploy-typesense-for-ruby-on-rails)
