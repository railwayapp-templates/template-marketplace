# Deploy OpenBao on Railway

Open-source secrets manager: store, rotate and control access to secrets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openbao-2)

## About

[OpenBao](https://github.com/openbao/openbao) is an open-source secrets manager (a Vault fork): it stores secrets, issues dynamic credentials and encrypts data.

This template runs the official `openbao/openbao` image with file storage on a volume at `/openbao/file`. The vault starts sealed and uninitialized. Open the URL right after deploy and initialize it in the UI: save the unseal keys and root token somewhere safe, because they are shown only once and anyone who reaches the URL first can initialize it. After a restart the vault must be unsealed again.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenBao | `openbao/openbao:latest` | Web service |

## Configuration

- **Start command:** `sh -c 'mkdir -p /openbao/file && printf '\''ui = true\nstorage "raft" {\n  path = "/openbao/file"\n  node_id = "railway"\n}\nlistener "tcp" {\n  address = "0.0.0.0:8080"\n  tls_disable = true\n}\napi_addr = "https://%s"\ncluster_addr = "http://127.0.0.1:8201"\n'\'' "$RAILWAY_PUBLIC_DOMAIN" > /tmp/c.hcl && exec bao server -config=/tmp/c.hcl'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/openbao/file`

**Category:** Other

[View on Railway →](https://railway.com/deploy/openbao-2)
