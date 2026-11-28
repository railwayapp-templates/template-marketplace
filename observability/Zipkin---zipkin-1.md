# Deploy Zipkin on Railway

Distributed tracing system that collects and shows request timing data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zipkin-1)

## About

[Zipkin](https://github.com/openzipkin/zipkin) is a distributed tracing system: it collects timing data from the services in your architecture and shows which calls were slow and where requests spent their time.

This template runs the official `openzipkin/zipkin:3` image with the default in-memory storage on port 9411. Traces are kept in memory and are lost when the service restarts; the UI and the span API are served from the same public URL. Zipkin has no built-in authentication, so anyone who knows the URL can view traces and post spans.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Zipkin | `openzipkin/zipkin:3` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/zipkin-1)
