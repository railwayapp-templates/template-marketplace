# Deploy VPN border0 on Railway

Zero-trust Border0 tunnel: SSO access to private services. [Oct '26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/overflowing-caring)

## About

This template deploys a Border0 connector that gives your team identity-aware, zero-trust access to private services — databases, admin panels, internal tools — without a VPN, without open ports, and with SSO (Google, GitHub, Microsoft) and policies on every connection.

Border0 replaces traditional VPN access with per-service tunnels governed by identity. The connector runs as a lightweight Railway service, registers with your Border0 organization using a connector token, and maintains encrypted sockets through the Border0 Global Edge. Authorized users reach your private services through those sockets; everyone else sees nothing. All access is authenticated, authorized by policy, and logged.

On Railway, the connector coexists with the services it protects: point a socket at any private-network service in the same project and it becomes reachable — for the right people only — without a public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| border0 | [contourkde/border0](https://github.com/contourkde/border0) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BORDER0_TOKEN` | (secret) | Border0 Service Account token |

**Category:** Authentication · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/overflowing-caring)
