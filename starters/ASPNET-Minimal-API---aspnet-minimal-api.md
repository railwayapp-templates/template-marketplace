# Deploy ASP.NET Minimal API on Railway

ASP.NET Core 10 Minimal API with Scalar, health checks and tracing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aspnet-minimal-api)

## About

ASP.NET Minimal API is a lean way to build HTTP APIs with ASP.NET Core 10 and C#: endpoints are plain lambdas grouped by feature, without controllers. This starter adds what a production API needs from day one: health checks, OpenAPI with a Scalar UI, ProblemDetails errors, request validation and OpenTelemetry tracing.

Railway builds the API from the repository's Dockerfile. The .NET 10 SDK restores and publishes the app, and the result runs on Microsoft's chiseled `aspnet:10.0` image: about 55 MB, no shell, non-root user. Railway routes the public domain to port 8080 and waits for `/health` before it switches traffic to a new deployment, so a broken release never goes live. Forwarded headers are enabled because Railway terminates TLS at its edge. Tracing is switched on for the service: Railway injects the `OTEL_*` variables and every request shows up as a trace without extra setup.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Api | [maxstue/aspnet-minimal-api](https://github.com/maxstue/aspnet-minimal-api) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes the public domain to. Keep it at 8080 unless you change the container port. |
| `OTEL_LOGS_EXPORTER` | none | OpenTelemetry log export. none, because Railway tracing accepts traces only. |
| `ASPNETCORE_HTTP_PORTS` | - | Port Kestrel listens on. References PORT so both always match. |
| `OTEL_METRICS_EXPORTER` | none | OpenTelemetry metric export. none, because Railway tracing accepts traces only. |
| `ASPNETCORE_ENVIRONMENT` | Production | ASP.NET Core environment. Production on Railway; use Development only for debugging. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** C#, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/aspnet-minimal-api)
