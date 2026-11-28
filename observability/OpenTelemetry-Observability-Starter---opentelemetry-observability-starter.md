# Deploy OpenTelemetry Observability Starter on Railway

Metrics, traces, logs, and alerts with OpenTelemetry and Grafana

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opentelemetry-observability-starter)

## About

OpenTelemetry Observability Starter collects application metrics, distributed traces, and structured logs in one Grafana workspace. It combines the OpenTelemetry Collector with Prometheus, Tempo, and Loki, plus two instrumented Python services. Follow a request across services, open its logs from a trace, and receive firing and resolved alerts through an HTTPS webhook.

This template deploys seven services and five persistent volumes. Grafana is the only public service; telemetry intake and backend queries use Railway's private network. The template generates credentials, provisions data sources and a dashboard, and configures two alert rules: demo API errors and Collector availability.

Set your HTTPS webhook URL before deployment. Once the services are healthy, open Grafana's generated domain and sign in with the generated `GF_SECURITY_ADMIN_USER` and `GF_SECURITY_ADMIN_PASSWORD` from its service variables. Send traffic to the private demo API from a service in the same environment, or connect your own application using an OpenTelemetry SDK and the Collector's authenticated OTLP HTTP endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Collector | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/services/collector) | Database |
| Grafana | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/services/grafana) | Web service |
| Downstream | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/examples/demo) | Worker |
| API | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/examples/demo) | Worker |
| Prometheus | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/services/prometheus) | Database |
| Loki | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/services/loki) | Database |
| Tempo | [DanielleWashington/railway-observability-starter](https://github.com/DanielleWashington/railway-observability-starter) (branch: main) (root: /stack/services/tempo) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Collector | 13133 | Collector health-check port. Send OTLP HTTP traffic to port 4318. |
| `OTLP_HTPASSWD` | Collector | - | Basic-auth credential used by both Collector OTLP receivers. |
| `OTLP_PASSWORD` | Collector | (secret) | Generated OTLP ingestion password shared with the demo services. The username is demo. |
| `LOKI_OTLP_BASE_URL` | Collector | - | Private Loki OTLP HTTP base URL for log ingestion. |
| `TEMPO_OTLP_BASE_URL` | Collector | - | Private Tempo OTLP HTTP endpoint for trace ingestion. |
| `PROMETHEUS_OTLP_BASE_URL` | Collector | - | Private Prometheus OTLP HTTP base URL for metric ingestion. |
| `PORT` | Grafana | 3000 | Internal HTTP port used by Grafana and its health check. |
| `LOKI_QUERY_URL` | Grafana | - | Private Loki query endpoint used by the provisioned data source. |
| `TEMPO_QUERY_URL` | Grafana | - | Private Tempo query endpoint used by the provisioned data source. |
| `ALERT_WEBHOOK_URL` | Grafana | - | HTTP(S) receiver for Grafana alert webhooks. Configure it to accept ALERT_WEBHOOK_TOKEN as a Bearer token. Required for notification delivery. |
| `GF_SERVER_ROOT_URL` | Grafana | - | Public HTTPS URL used for Grafana links and redirects. |
| `ALERT_WEBHOOK_TOKEN` | Grafana | (secret) | Generated Bearer token sent to the webhook receiver. Configure your receiver to accept this value. |
| `PROMETHEUS_QUERY_URL` | Grafana | - | Private Prometheus query endpoint used by dashboards and alert rules. |
| `GF_SECURITY_ADMIN_USER` | Grafana | (secret) | Generated initial Grafana administrator username. Read it from service variables after deployment. |
| `GF_SECURITY_SECRET_KEY` | Grafana | (secret) | Generated key for encrypting Grafana secrets. Keep stable while retaining the Grafana volume. |
| `GF_USERS_ALLOW_SIGN_UP` | Grafana | false | Disable public account registration. |
| `GF_AUTH_ANONYMOUS_ENABLED` | Grafana | false | Require users to sign in to Grafana. |
| `GF_SECURITY_COOKIE_SECURE` | Grafana | true | Send Grafana session cookies only over HTTPS. |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana | (secret) | Generated initial Grafana administrator password. Read it from service variables after deployment. |
| `PORT` | Downstream | 8080 | Internal demo HTTP port. The demo stays private to this project. |
| `OTLP_PASSWORD` | Downstream | (secret) | Generated ingestion password referenced from the Collector. |
| `OTLP_USERNAME` | Downstream | (secret) | Username for the Collector Basic-auth credential. |
| `DEMO_TEST_TOKEN` | Downstream | (secret) | Token protecting the demo test-flush endpoint; shared by both demo services. |
| `OTEL_SERVICE_NAME` | Downstream | demo-downstream | Service identity used in metrics, logs, and distributed traces. |
| `DEPLOYMENT_ENVIRONMENT` | Downstream | railway-template | Environment label attached to the demo telemetry. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Downstream | - | Private Collector OTLP HTTP endpoint for all three signals. |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | Downstream | http/protobuf | Use the HTTP/protobuf OTLP transport. |
| `PORT` | API | 8080 | Internal demo HTTP port. The demo stays private to this project. |
| `OTLP_PASSWORD` | API | (secret) | Generated ingestion password referenced from the Collector. |
| `OTLP_USERNAME` | API | (secret) | Username for the Collector Basic-auth credential. |
| `DOWNSTREAM_URL` | API | - | Private downstream demo endpoint used to create a distributed trace across both services. |
| `DEMO_TEST_TOKEN` | API | (secret) | Token protecting the demo test-flush endpoint; shared by both demo services. |
| `OTEL_SERVICE_NAME` | API | demo-api | Service identity used in metrics, logs, and distributed traces. |
| `DEPLOYMENT_ENVIRONMENT` | API | railway-template | Environment label attached to the demo telemetry. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | API | - | Private Collector OTLP HTTP endpoint for all three signals. |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | API | http/protobuf | Use the HTTP/protobuf OTLP transport. |
| `PORT` | Prometheus | 9090 | Internal Prometheus HTTP port for ingestion, queries, and readiness. |
| `COLLECTOR_METRICS_HOST` | Prometheus | - | Private Collector hostname for scraping pipeline health metrics on port 8888. |
| `PORT` | Loki | 3100 | Internal Loki HTTP port for log ingestion, queries, and readiness. |
| `PORT` | Tempo | 3200 | Internal Tempo query and readiness port. Trace ingestion uses port 4318. |

## Configuration

- **Healthcheck:** `/ready`
- **Volume:** `/var/lib/otelcol`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/grafana`
- **Healthcheck:** `/health`
- **Healthcheck:** `/api/v1/status/runtimeinfo`
- **Volume:** `/prometheus`
- **Volume:** `/var/loki`
- **Volume:** `/var/tempo`

**Category:** Observability · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/opentelemetry-observability-starter)
