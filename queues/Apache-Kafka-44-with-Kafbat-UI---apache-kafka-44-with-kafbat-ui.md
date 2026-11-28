# Deploy Apache Kafka 4.4 with Kafbat UI on Railway

Kafka 4.4 broker in KRaft mode with SASL auth and a login-protected UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-kafka-44-with-kafbat-ui)

## About

Apache Kafka is the open-source distributed event streaming platform used for data pipelines, event-driven microservices, streaming analytics and log aggregation. This template runs Kafka 4.4 as a single KRaft node (no ZooKeeper) with SASL/SCRAM authentication, reachable privately and through a TCP proxy, plus Kafbat UI behind a login.

Kafka needs a persistent log directory, listeners whose advertised addresses match how each client reaches the broker, and authentication before any port faces the internet. This community template builds the official `apache/kafka` image (pinned by digest) with a start script that formats KRaft storage on first boot, advertises the Railway private domain to services inside the project and the TCP proxy address to clients outside, listens dual-stack, sizes the JVM heap from the service's memory limit, and re-applies the SCRAM user from the service variables on every start. A private `/healthz` gives Railway a real readiness signal. Kafbat UI connects over the private network and is protected by its login form.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kafka | [baranberkay96/kafka-railway](https://github.com/baranberkay96/kafka-railway) (branch: main) (root: /services/kafka) | Database |
| Kafka UI | `kafbat/kafka-ui:v1.5.1@sha256:c0585fdfed6a9b8adedc3b0965113d4a84f292d61e58a2c7dcc603394defb7d1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Kafka | 8080 | Private healthcheck port (GET /healthz), not a Kafka port. |
| `KAFKA_HEAP_MB` | Kafka | - | JVM heap in MB. Empty = 25% of the memory limit (256-1024). |
| `KAFKA_SASL_PASSWORD` | Kafka | (secret) | Password of that user (12+ chars), re-applied at every start. |
| `KAFKA_SASL_USERNAME` | Kafka | (secret) | SASL/SCRAM user for clients and the UI. |
| `KAFKA_NUM_PARTITIONS` | Kafka | 3 | Partitions for auto-created topics. |
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka | - | Bootstrap address for Railway services (SASL_PLAINTEXT, SCRAM-SHA-512). |
| `KAFKA_AUTO_CREATE_TOPICS` | Kafka | true | Create topics on first use (false = create them explicitly). |
| `KAFKA_LOG_RETENTION_HOURS` | Kafka | 168 | How long messages are kept (hours). |
| `KAFKA_PUBLIC_BOOTSTRAP_SERVERS` | Kafka | - | Bootstrap address from outside Railway through the TCP proxy. |
| `PORT` | Kafka UI | 8080 | Same port, for Railway's healthcheck. |
| `AUTH_TYPE` | Kafka UI | LOGIN_FORM | Kafbat UI login form (keep it; DISABLED would open the UI to anyone). |
| `SERVER_PORT` | Kafka UI | 8080 | Port the UI listens on. |
| `KAFKA_CLUSTERS_0_NAME` | Kafka UI | railway | Cluster name shown in the UI. |
| `DYNAMIC_CONFIG_ENABLED` | Kafka UI | false | Allow editing cluster connections in the UI. |
| `SPRING_SECURITY_USER_NAME` | Kafka UI | admin | UI login name. |
| `SPRING_SECURITY_USER_PASSWORD` | Kafka UI | (secret) | UI login password. |
| `KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS` | Kafka UI | - | Kafka on the private network. |
| `KAFKA_CLUSTERS_0_PROPERTIES_SASL_MECHANISM` | Kafka UI | SCRAM-SHA-512 | SASL mechanism. |
| `KAFKA_CLUSTERS_0_PROPERTIES_SASL_JAAS_CONFIG` | Kafka UI | - | SASL login built from the Kafka service's user and password. |
| `KAFKA_CLUSTERS_0_PROPERTIES_SECURITY_PROTOCOL` | Kafka UI | SASL_PLAINTEXT | Kafka client security protocol. |

## Configuration

- **Healthcheck:** `/healthz`
- **TCP Proxies:** 9093
- **Volume:** `/var/lib/kafka/data`
- **Healthcheck:** `/actuator/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Queues · **Tags:** kafka, apache-kafka, kraft, streaming, event-streaming · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/apache-kafka-44-with-kafbat-ui)
