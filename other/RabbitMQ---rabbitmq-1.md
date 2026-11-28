# Deploy RabbitMQ on Railway

RabbitMQ message broker with the management web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rabbitmq-1)

## About

[RabbitMQ](https://github.com/rabbitmq/rabbitmq-server) is an open source message broker supporting AMQP, MQTT and streams, with a web management UI.

This template runs the official `rabbitmq:4-management` image with a volume at `/var/lib/rabbitmq`. The management UI is public on port 15672; sign in as `admin` with the generated `RABBITMQ_DEFAULT_PASS` (see the service variables). Other services in the same Railway project reach AMQP on port 5672 through the private domain `rabbitmq.railway.internal` (adjust to the service name).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RabbitMQ | `rabbitmq:4-management` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `RABBITMQ_DEFAULT_USER` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/rabbitmq`

**Category:** Other

[View on Railway →](https://railway.com/deploy/rabbitmq-1)
