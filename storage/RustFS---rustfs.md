# Deploy RustFS on Railway

S3-compatible object storage with persistent data, generated credentials, and a web console.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rustfs)

## About

# Deploy RustFS on Railway

S3-compatible object storage with a separate administration console. This template runs the official `rustfs/rustfs:1.0.6` image, the latest stable release verified on November 17, 2026.

## Included configuration

- Persistent `/data` volume and explicit `RUSTFS_VOLUMES=/data`.
- S3 API on port **9000** and web console on port **9001**, with a Railway HTTPS domain for each listener.
- Independently generated root access and secret keys; no shared default password.
- Railway startup readiness check at `/health/ready` on port 9000, with a 300-second timeout and bounded restart retries.
- The official image entrypoint is retained. No startup package downloads or custom shell wrapper.

## First deployment

1. Open **Settings > Networking** and identify the domain targeting port 9001. Open that domain to access the console.
2. Retrieve `RUSTFS_ACCESS_KEY` and `RUSTFS_SECRET_KEY` from the service Variables tab and sign in. Keep these credentials private.
3. Create a bucket and least-privilege application credentials. Do not embed root credentials in a browser or mobile application.
4. Configure your S3 SDK with the HTTPS domain targeting port 9000, the generated application credentials, and path-style addressing unless you have explicitly configured virtual-hosted buckets. Do not use the console domain as the S3 endpoint.

The two public domains are distinct. Check their target ports rather than assuming `RAILWAY_PUBLIC_DOMAIN` identifies the console.

## Production considerations

This is a **single-node** installation on one Railway volume, not a replicated cluster or a substitute for backups. Keep one replica. Choose a volume size for the stored objects and configure scheduled backups plus an off-platform recovery plan appropriate to your data.

Railway volumes are root-owned; `RAILWAY_RUN_UID=0` makes the mount writable by this official non-root image. Do not remove that override unless you provision the volume ownership for the image user. A hardened custom image can initialize ownership and drop privileges, but this template does not silently replace the upstream entrypoint or use world-writable permissions.

Use HTTPS, rotate root credentials, configure CORS to the actual application origins, and restrict administration access where possible. Large uploads, streaming, and S3 client timeouts must also fit Railway's current HTTP proxy limits. Logs are available through Railway; object durability depends on the persistent volume, not the container filesystem.

Version upgrades are explicit: back up the volume, review release notes, then update the image tag. Updating this marketplace template does not upgrade an existing deployment.

## References

- [RustFS release 1.0.6](https://github.com/rustfs/rustfs/releases/tag/1.0.6)
- [Official Docker installation](https://docs.rustfs.com/en/installation/container/docker)
- [Health and readiness endpoints](https://docs.rustfs.com/en/operations/status-check)
- [Railway volumes](https://docs.railway.com/volumes)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RustFS | `rustfs/rustfs:1.0.6` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9000 | Internal S3 API and Railway healthcheck port; keep 9000. |
| `RUSTFS_ADDRESS` | 0.0.0.0:9000 | S3 API listener. The public API domain must target port 9000. |
| `RUSTFS_VOLUMES` | /data | Persistent object-storage directory. Must match the volume mount. |
| `RUSTFS_ACCESS_KEY` | - | Generated root access key. Create scoped application credentials after deployment. |
| `RUSTFS_SECRET_KEY` | (secret) | Generated root secret key. Treat as a password; do not share with client-side applications. |
| `RUSTFS_CONSOLE_ENABLE` | true | Enable the embedded RustFS administration console. |
| `RUSTFS_CONSOLE_ADDRESS` | 0.0.0.0:9001 | Web console listener. The separate console domain must target port 9001. |
| `RUSTFS_OBS_LOGGER_LEVEL` | info | Operational log verbosity; avoid debug logging in production. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/rustfs)
