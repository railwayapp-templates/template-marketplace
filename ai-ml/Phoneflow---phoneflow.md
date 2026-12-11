# Deploy Phoneflow on Railway

The Open Source Voice Agent Platform

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/phoneflow)

## About

Phoneflow is an open-source platform for building voice agents: connect nodes on a canvas, deploy agents to handle inbound and outbound phone calls, and monitor every call with its transcript, recording and cost.

[<img src="https://img.youtube.com/vi/2oKsQKwafv4/sddefault.jpg" alt="Video" style="width: 100%;">](https://www.youtube.com/watch?v=2oKsQKwafv4 "Watch the video")

This template deploys the full Phoneflow stack from its published Docker images: web app, API, background worker, voice agent and a one-off migration job, plus Postgres, Redis, Qdrant and SeaweedFS.

Calls run through LiveKit, either LiveKit Cloud or your own instance. Phone numbers from any SIP provider (Twilio, Telnyx, …) can be added later in the app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `phoneflow/app:latest` | Web service |
| api | `phoneflow/api:latest` | Web service |
| seaweedfs | `chrislusf/seaweedfs:4.53` | Web service |
| migrate | `phoneflow/migrate:latest` | Worker |
| redis | `redis:8.2` | Database |
| qdrant | `qdrant/qdrant:v1.20.0` | Database |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| worker | `phoneflow/worker:latest` | Worker |
| voice-agent | `phoneflow/voice-agent:latest` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | app | 8080 | Port the web app listens on |
| `API_URL` | app | - | URL of the API, copied from the API service |
| `FRONTEND_URL` | app | - | URL of the web app, copied from the API service |
| `PUBLIC_S3_URL` | app | - | Public URL for files in the public storage bucket, set automatically |
| `PORT` | api | 3000 | Port the API listens on |
| `API_URL` | api | - | URL of the API on your own domain, e.g. https://api.example.com. Must share the parent domain with FRONTEND_URL |
| `API_TOKEN` | api | (secret) | Generated token the worker and voice agent use to call the API |
| `REDIS_URL` | api | - | Redis connection URL for job queues, set automatically |
| `LIVEKIT_URL` | api | - | Your LiveKit Cloud project URL (wss://your-project.livekit.cloud), from LiveKit Cloud → Settings |
| `DATABASE_URL` | api | - | Postgres connection URL, set automatically |
| `FRONTEND_URL` | api | - | URL of the web app on your own domain, e.g. https://app.example.com. Must share the parent domain with API_URL |
| `PUBLIC_S3_URL` | api | - | Public URL for files in the public bucket, set automatically |
| `ENCRYPTION_KEY` | api | - | Generated key that encrypts stored secrets and signs sessions. Do not change it after deploying |
| `LIVEKIT_API_KEY` | api | (secret) | Your LiveKit Cloud API key, from LiveKit Cloud → Settings → Keys |
| `PUBLIC_S3_BUCKET` | api | phoneflow-public | Bucket for public files like profile pictures |
| `PUBLIC_S3_REGION` | api | us-east-1 | Storage region for public files |
| `PRIVATE_S3_BUCKET` | api | phoneflow-private | Bucket for private files like call recordings |
| `PRIVATE_S3_REGION` | api | us-east-1 | Storage region for private files |
| `LIVEKIT_API_SECRET` | api | (secret) | Your LiveKit Cloud API secret, from LiveKit Cloud → Settings → Keys |
| `PUBLIC_S3_ENDPOINT` | api | - | Storage endpoint for public files like profile pictures, set automatically |
| `PRIVATE_S3_ENDPOINT` | api | - | Storage endpoint for private files like call recordings, set automatically |
| `PUBLIC_S3_ACCESS_KEY` | api | - | Storage access key for public files, set automatically |
| `PUBLIC_S3_SECRET_KEY` | api | (secret) | Storage secret key for public files, set automatically |
| `PRIVATE_S3_ACCESS_KEY` | api | - | Storage access key for private files, set automatically |
| `PRIVATE_S3_SECRET_KEY` | api | (secret) | Storage secret key for private files, set automatically |
| `S3_CONFIG` | seaweedfs | - | Storage access configuration: full access with the generated keys, and anonymous read-only access to the public bucket |
| `S3_ACCESS_KEY` | seaweedfs | - | Generated storage access key |
| `S3_SECRET_KEY` | seaweedfs | (secret) | Generated storage secret key |
| `DATABASE_URL` | migrate | - | Postgres connection URL, set automatically |
| `REDISHOST` | redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | redis | 6379 | Port that Redis listens on |
| `REDISUSER` | redis | default | Username for authenticating with Redis |
| `REDIS_URL` | redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | redis | (secret) | Randomly generated password for authenticating with Redis |
| `QDRANT__SERVICE__API_KEY` | qdrant | (secret) | Generated API key that protects the vector database |
| `QDRANT__SERVICE__ENABLE_STATIC_CONTENT` | qdrant | false | Disables Qdrant's built-in web dashboard |
| `POSTGRES_DB` | postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | postgres | (secret) | Password to connect to DB |
| `API_URL` | worker | - | Internal URL of the API, set automatically |
| `API_TOKEN` | worker | (secret) | Token for calling the API, set automatically |
| `REDIS_URL` | worker | - | Redis connection URL, set automatically |
| `EMAIL_FROM` | worker | - | Sender address for emails, for example Phoneflow <noreply@yourdomain.com> |
| `EMAIL_HOST` | worker | - | SMTP server host, for example smtp.resend.com |
| `EMAIL_PORT` | worker | - | SMTP server port, usually 465. For port 587, also add EMAIL_SECURE=false |
| `EMAIL_USER` | worker | (secret) | SMTP username |
| `QDRANT_URL` | worker | - | Internal URL of the vector database, set automatically |
| `EMAIL_PASSWORD` | worker | (secret) | SMTP password |
| `OPENAI_API_KEY` | worker | (secret) | OpenAI API key, used for knowledge-base embeddings and post-call data extraction |
| `QDRANT_API_KEY` | worker | (secret) | Vector database API key, set automatically |
| `API_URL` | voice-agent | - | Internal URL of the API, set automatically |
| `API_TOKEN` | voice-agent | (secret) | Token for calling the API, set automatically |
| `QDRANT_URL` | voice-agent | - | Internal URL of the vector database, set automatically |
| `LIVEKIT_URL` | voice-agent | - | LiveKit Cloud project URL, copied from the API service |
| `HOPPER_API_KEY` | voice-agent | (secret) | Hopper API key |
| `OPENAI_API_KEY` | voice-agent | (secret) | OpenAI API key, copied from the worker service |
| `QDRANT_API_KEY` | voice-agent | (secret) | Vector database API key, set automatically |
| `LIVEKIT_API_KEY` | voice-agent | (secret) | LiveKit Cloud API key, copied from the API service |
| `FISHAUDIO_API_KEY` | voice-agent | (secret) | Fish Audio API key for text-to-speech |
| `ASSEMBLYAI_API_KEY` | voice-agent | (secret) | AssemblyAI API key for speech-to-text |
| `LIVEKIT_API_SECRET` | voice-agent | (secret) | LiveKit Cloud API secret, copied from the API service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Start command:** `sh -c 'echo "$S3_CONFIG" > /s3.json && (until echo s3.bucket.list | weed shell; do sleep 1; done; echo s3.bucket.create -name phoneflow-private | weed shell; echo s3.bucket.create -name phoneflow-public | weed shell) >/dev/null 2>&1 & exec weed server -dir=/data -s3 -s3.port=8333 -s3.config=/s3.json -volume.max=100'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/qdrant/storage`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/phoneflow)
