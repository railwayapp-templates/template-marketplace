# Deploy FFmpeg 9 Media Processing API on Railway

FFmpeg REST API: convert, thumbnails, audio; queue workers, Bucket output.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ffmpeg-9-media-processing-api)

## About

FFmpeg is the open-source toolkit behind most video and audio processing. This template turns FFmpeg 9.1 into a private HTTP API: send a file or a URL, pick an operation (convert, extract audio, thumbnail, frames, GIF, probe or your own FFmpeg arguments) and download the result. An API key is generated at deploy time.

> Community template, not affiliated with the FFmpeg project.

Running FFmpeg as a service needs more than the binary: uploads must be stored somewhere, long encodes must not block the web server, and one oversized request must not take the whole service down. This template splits the work into an API service and a worker service connected by a Redis queue. Uploads and results live in a Railway Bucket, so the API and the workers share files without a shared disk, and outputs are served by download or a short-lived direct link.

Every job has limits: input size (500 MB by default), output size (2 GB), wall-clock time (30 minutes) and queue length. FFmpeg runs as an unprivileged user without network protocols, and URL inputs are refused when they point at private addresses. Results and job records are deleted automatically after 24 hours.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FFmpeg Worker | [baranberkay96/ffmpeg-api-railway](https://github.com/baranberkay96/ffmpeg-api-railway) (branch: main) (root: /services/ffmpeg) | Worker |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| FFmpeg API | [baranberkay96/ffmpeg-api-railway](https://github.com/baranberkay96/ffmpeg-api-railway) (branch: main) (root: /services/ffmpeg) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | FFmpeg Worker | 8080 | Private port of the worker's /healthz (healthcheck only, no public domain). |
| `ROLE` | FFmpeg Worker | worker | Process role of this service: worker. |
| `REDIS_URL` | FFmpeg Worker | - | Redis connection (job queue and job records). |
| `S3_BUCKET` | FFmpeg Worker | - | Railway Bucket name (uploads and outputs). |
| `S3_REGION` | FFmpeg Worker | - | Railway Bucket region. |
| `S3_ENDPOINT` | FFmpeg Worker | - | Railway Bucket S3 endpoint. |
| `MAX_INPUT_MB` | FFmpeg Worker | - | Largest URL download per job (same as the API). |
| `MAX_OUTPUT_MB` | FFmpeg Worker | - | Largest output per job (same as the API). |
| `FFMPEG_THREADS` | FFmpeg Worker | - | Optional. Threads per FFmpeg job; empty = from the service's CPU limit (max 8). |
| `RETENTION_HOURS` | FFmpeg Worker | - | Outputs older than this are deleted from the Bucket. |
| `S3_ACCESS_KEY_ID` | FFmpeg Worker | - | Railway Bucket access key. |
| `ALLOW_PRIVATE_URLS` | FFmpeg Worker | false | Allow input/callback URLs on private networks (e.g. other Railway services). Keep false unless needed. |
| `WORKER_CONCURRENCY` | FFmpeg Worker | 1 | Jobs this worker runs at the same time. Prefer more replicas over a higher value. |
| `JOB_TIMEOUT_SECONDS` | FFmpeg Worker | - | Wall-clock limit per job (same as the API). |
| `S3_SECRET_ACCESS_KEY` | FFmpeg Worker | (secret) | Railway Bucket secret key. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by the FFmpeg API and workers. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | FFmpeg API | 8080 | HTTP port of the API (public domain target and healthcheck). |
| `ROLE` | FFmpeg API | api | Process role of this service: api. |
| `API_KEY` | FFmpeg API | (secret) | API key, generated at deploy. Send it as 'Authorization: Bearer' or 'X-API-Key'. 16-256 characters, no spaces; anything else locks the API. |
| `REDIS_URL` | FFmpeg API | - | Redis connection (job queue and job records). |
| `S3_BUCKET` | FFmpeg API | - | Railway Bucket name (uploads and outputs). |
| `S3_REGION` | FFmpeg API | - | Railway Bucket region. |
| `S3_ENDPOINT` | FFmpeg API | - | Railway Bucket S3 endpoint. |
| `MAX_INPUT_MB` | FFmpeg API | 500 | Largest upload or URL download per job, in MB. |
| `MAX_OUTPUT_MB` | FFmpeg API | 2000 | Largest output file per job, in MB; FFmpeg stops at this size and the job fails. |
| `MAX_QUEUED_JOBS` | FFmpeg API | 100 | Queue length at which new jobs get HTTP 429. |
| `RETENTION_HOURS` | FFmpeg API | 24 | Hours that job records and output files are kept before automatic deletion. |
| `S3_ACCESS_KEY_ID` | FFmpeg API | - | Railway Bucket access key. |
| `ALLOW_CUSTOM_ARGS` | FFmpeg API | true | Allow the 'custom' operation (your own FFmpeg arguments, validated). false disables it. |
| `SYNC_WAIT_SECONDS` | FFmpeg API | 300 | How long /v1/run and /v1/probe wait for a result before answering 202 (max 840). |
| `JOB_TIMEOUT_SECONDS` | FFmpeg API | 1800 | Wall-clock limit per job; FFmpeg is stopped after it. |
| `S3_SECRET_ACCESS_KEY` | FFmpeg API | (secret) | Railway Bucket secret key. |
| `PRESIGNED_URL_SECONDS` | FFmpeg API | 3600 | Lifetime of the direct Bucket download URL returned with finished jobs. |

## Configuration

- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** ffmpeg, video, audio, transcoding, media · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/ffmpeg-9-media-processing-api)
