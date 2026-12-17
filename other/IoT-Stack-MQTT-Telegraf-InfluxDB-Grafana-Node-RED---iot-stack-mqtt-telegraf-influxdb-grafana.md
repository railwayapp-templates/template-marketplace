# Deploy IoT Stack (MQTT, Telegraf, InfluxDB, Grafana, Node-RED) on Railway

IoT stack: MQTT (Mosquitto), Telegraf, InfluxDB 2, Grafana and Node-RED

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/iot-stack-mqtt-telegraf-influxdb-grafana)

## About

This template deploys five services that are already connected over Railway's private network: **Mosquitto** (MQTT broker), **Telegraf** (subscribes to MQTT and writes to InfluxDB), **InfluxDB 2** (time-series database), **Grafana** (dashboards) and **Node-RED** (flows). Devices reach the broker through a Railway TCP proxy with username and password.

Every stateful component runs as its own service with a persistent volume, a pinned image version and a health check. Grafana, Node-RED and InfluxDB get public HTTPS domains; Telegraf stays private. The InfluxDB datasource and a sample dashboard are provisioned in Grafana, and Node-RED starts with a starter flow that is already connected to the broker. All passwords and the InfluxDB token are generated at deploy time and shared between services through Railway variable references.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Node-RED | [vergissberlin/railwayapp-iot-stack](https://github.com/vergissberlin/railwayapp-iot-stack) (root: nodered) | Web service |
| Telegraf | [vergissberlin/railwayapp-iot-stack](https://github.com/vergissberlin/railwayapp-iot-stack) (root: telegraf) | Worker |
| InfluxDB | [vergissberlin/railwayapp-iot-stack](https://github.com/vergissberlin/railwayapp-iot-stack) (root: influxdb) | Web service |
| Grafana | [vergissberlin/railwayapp-iot-stack](https://github.com/vergissberlin/railwayapp-iot-stack) (root: grafana) | Web service |
| Mosquitto | [vergissberlin/railwayapp-iot-stack](https://github.com/vergissberlin/railwayapp-iot-stack) (root: mosquitto) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Node-RED | 1880 | Port the service listens on. Do not change. |
| `MQTT_HOST` | Node-RED | - | Private domain of the Mosquitto broker. |
| `MQTT_PASS` | Node-RED | - | Generated MQTT broker password. |
| `MQTT_PORT` | Node-RED | 1883 | MQTT port on the private network. |
| `MQTT_USER` | Node-RED | (secret) | MQTT broker username. |
| `INFLUXDB_ORG` | Node-RED | - | InfluxDB organization. |
| `INFLUXDB_URL` | Node-RED | - | Private URL of InfluxDB. |
| `INFLUXDB_TOKEN` | Node-RED | (secret) | InfluxDB API token. |
| `INFLUXDB_BUCKET` | Node-RED | - | InfluxDB bucket. |
| `NODE_RED_PASSWORD` | Node-RED | (secret) | Generated Node-RED editor password. |
| `NODE_RED_USERNAME` | Node-RED | (secret) | Node-RED editor username. |
| `NODE_RED_CREDENTIAL_SECRET` | Node-RED | (secret) | Generated key that encrypts stored flow credentials. |
| `PORT` | Telegraf | 8080 | Port the service listens on. Do not change. |
| `MQTT_HOST` | Telegraf | - | Private domain of the Mosquitto broker. |
| `MQTT_PASS` | Telegraf | - | Generated MQTT broker password. |
| `MQTT_PORT` | Telegraf | 1883 | MQTT port on the private network. |
| `MQTT_USER` | Telegraf | (secret) | MQTT broker username. |
| `MQTT_TOPIC` | Telegraf | iot/+/telemetry | Topic filter Telegraf subscribes to. Devices publish JSON to iot/<device>/telemetry. |
| `INFLUXDB_ORG` | Telegraf | - | InfluxDB organization. |
| `INFLUXDB_URL` | Telegraf | - | Private URL of InfluxDB. |
| `INFLUXDB_TOKEN` | Telegraf | (secret) | InfluxDB API token. |
| `INFLUXDB_BUCKET` | Telegraf | - | InfluxDB bucket. |
| `PORT` | InfluxDB | 8086 | Port the service listens on. Do not change. |
| `DOCKER_INFLUXDB_INIT_ORG` | InfluxDB | iot | Initial organization. |
| `DOCKER_INFLUXDB_INIT_MODE` | InfluxDB | setup | Initialize only an empty data volume. |
| `DOCKER_INFLUXDB_INIT_BUCKET` | InfluxDB | iot | Initial bucket that receives the telemetry. |
| `DOCKER_INFLUXDB_INIT_PASSWORD` | InfluxDB | (secret) | Generated InfluxDB administrator password. |
| `DOCKER_INFLUXDB_INIT_USERNAME` | InfluxDB | (secret) | Initial InfluxDB administrator username. |
| `DOCKER_INFLUXDB_INIT_ADMIN_TOKEN` | InfluxDB | (secret) | Generated InfluxDB admin token used by Telegraf and Grafana. |
| `PORT` | Grafana | 3000 | Port the service listens on. Do not change. |
| `INFLUXDB_ORG` | Grafana | - | InfluxDB organization. |
| `INFLUXDB_URL` | Grafana | - | Private URL of InfluxDB. |
| `INFLUXDB_TOKEN` | Grafana | (secret) | InfluxDB API token. |
| `INFLUXDB_BUCKET` | Grafana | - | InfluxDB bucket. |
| `GF_SERVER_ROOT_URL` | Grafana | - | Public HTTPS URL of Grafana. |
| `GF_SECURITY_ADMIN_USER` | Grafana | (secret) | Grafana administrator username. |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana | (secret) | Generated Grafana administrator password. |
| `MQTT_PASS` | Mosquitto | - | Generated MQTT broker password. |
| `MQTT_USER` | Mosquitto | (secret) | MQTT broker username. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/influxdb2`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/grafana`
- **TCP Proxies:** 1883
- **Volume:** `/mosquitto/data`

**Category:** Other · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/iot-stack-mqtt-telegraf-influxdb-grafana)
