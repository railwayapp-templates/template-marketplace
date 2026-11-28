# Deploy Kafka Native on Railway

Kafka Native broker and Kafbat UI. Low memory, KRaft, login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kafka-native)

## About

Apache Kafka compiled with GraalVM (`apache/kafka-native`) and [Kafbat Kafka UI](https://ui.docs.kafbat.io/) 1.5.0. The native broker uses a few hundred megabytes of RAM instead of a full JVM heap. Kafbat is the maintained Kafka UI.

This is a single combined KRaft node. There is no ZooKeeper. The broker is reachable only on the private network. Kafka UI is public through a generated Railway domain on port 8080, and it has a generated login.

Apache marks the native image as experimental and intended for development and testing.

The broker image is `apache/kafka-native:4.3.1`. It runs as one process that is both broker and controller. A volume at `/var/lib/kafka/data` keeps topic logs across deploys. Logs live in `/var/lib/kafka/data/kraft`, one level below the mount, so Railway's `lost+found` directory does not stop Kafka from booting. The broker is limited to 0.5 vCPU and 512 MB.

Kafka UI uses `ghcr.io/kafbat/kafka-ui:v1.5.0`. It joins the broker over the private network. The UI is the only public service. Its heap is `-Xms128m -Xmx384m` inside a 1 GB limit, which is enough for it to finish starting.

| Service | Image | Network |
| --- | --- | --- |
| Kafka | `apache/kafka-native:4.3.1` | private port 9092, volume at `/var/lib/kafka/data` |
| Kafka UI | `ghcr.io/kafbat/kafka-ui:v1.5.0` | generated public domain on port 8080 |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kafka UI | `ghcr.io/kafbat/kafka-ui:v1.5.0` | Database |
| Kafka | `apache/kafka-native:4.3.1` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | Kafka UI | 8080 |
| `AUTH_TYPE` | Kafka UI | LOGIN_FORM |
| `JAVA_OPTS` | Kafka UI | -Xms128m -Xmx384m |
| `SERVER_PORT` | Kafka UI | 8080 |
| `KAFKA_CLUSTERS_0_NAME` | Kafka UI | railway |
| `DYNAMIC_CONFIG_ENABLED` | Kafka UI | true |
| `SPRING_SECURITY_USER_NAME` | Kafka UI | admin |
| `SPRING_SECURITY_USER_PASSWORD` | Kafka UI | (secret) |
| `KAFKA_CLUSTERS_0_PROPERTIES_SECURITY_PROTOCOL` | Kafka UI | PLAINTEXT |
| `KAFKA_NODE_ID` | Kafka | 1 |
| `KAFKA_LOG_DIRS` | Kafka | /var/lib/kafka/data/kraft |
| `KAFKA_LISTENERS` | Kafka | PLAINTEXT://:9092,CONTROLLER://:9093 |
| `KAFKA_PROCESS_ROLES` | Kafka | broker,controller |
| `KAFKA_NUM_PARTITIONS` | Kafka | 1 |
| `KAFKA_LOG4J_ROOT_LOGLEVEL` | Kafka | WARN |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | Kafka | 1@localhost:9093 |
| `KAFKA_AUTO_CREATE_TOPICS_ENABLE` | Kafka | true |
| `KAFKA_CONTROLLER_LISTENER_NAMES` | Kafka | CONTROLLER |
| `KAFKA_DEFAULT_REPLICATION_FACTOR` | Kafka | 1 |
| `KAFKA_INTER_BROKER_LISTENER_NAME` | Kafka | PLAINTEXT |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR` | Kafka | 1 |
| `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP` | Kafka | CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS` | Kafka | 0 |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | Kafka | 1 |
| `KAFKA_SHARE_COORDINATOR_STATE_TOPIC_MIN_ISR` | Kafka | 1 |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` | Kafka | 1 |
| `KAFKA_SHARE_COORDINATOR_STATE_TOPIC_REPLICATION_FACTOR` | Kafka | 1 |

## Configuration

- **Healthcheck:** `/actuator/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/kafka/data`

**Category:** Queues

[View on Railway →](https://railway.com/deploy/kafka-native)
