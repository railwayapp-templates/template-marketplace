# Deploy Convex Backend on Railway

Self-hosted Convex reactive database and backend

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/convex-backend-1)

## About

[Convex Backend](https://github.com/get-convex/convex-backend) is the open-source reactive database and backend behind Convex, with queries, mutations, actions, file storage and search.

This template runs the official `ghcr.io/convex/convex-backend:latest` image with SQLite storage on a persistent volume at `/convex/data`. A random instance secret is generated, and an admin key derived from it is printed in the deploy logs on every start (search for `CONVEX ADMIN KEY`). Set `CONVEX_SELF_HOSTED_URL` to your public URL and `CONVEX_SELF_HOSTED_ADMIN_KEY` to that key in your Convex project, then run `npx convex dev`. The dashboard is a separate image and is not included.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Convex Backend | `ghcr.io/convex/convex-backend:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `INSTANCE_SECRET` | (secret) |

## Configuration

- **Start command:** `sh -c 'cd /convex; echo "CONVEX ADMIN KEY: $(./generate_admin_key.sh | tail -n 1)"; exec ./run_backend.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/convex/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/convex-backend-1)
