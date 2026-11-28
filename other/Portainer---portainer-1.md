# Deploy Portainer on Railway

Container management UI for Docker, Kubernetes and Swarm environments

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/portainer-1)

## About

[Portainer](https://github.com/portainer/portainer) is a web UI for managing container environments: Docker, Swarm and Kubernetes hosts, stacks, images and volumes.

This template runs the official `portainer/portainer-ce:lts` image with a persistent volume at `/data`. On first visit you create the admin user; do this promptly after deploy, because anyone who reaches the URL first can create it. Railway has no Docker socket, so connect remote hosts through the Portainer Agent or Edge Agent.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Portainer | `portainer/portainer-ce:lts` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/portainer-1)
