# Deploy FFmpeg on Railway

FFmpeg REST API and web UI: convert video, audio and images over HTTP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ffmpeg)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ffmpeg?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ffmpeg)

[FFmpeg](https://github.com/FFmpeg/FFmpeg) is the open-source tool behind most video and audio conversion. This template runs it as a service: an HTTP API that converts video to MP4 or GIF, extracts audio and frames, converts audio to MP3 or WAV, converts and resizes images and reads media metadata, plus a small password-protected web page for doing the same by hand. It is built on the open-source FFmpeg REST API (ffmpeg-rest 1.2.0, FFmpeg 7.1), locked with a generated token, and tuned so video jobs also run on small plans.

This is a community template, not made or supported by the FFmpeg project or the ffmpeg-rest author.

Two services are deployed: **FFmpeg** (the API, its worker and their job queue) and **FFmpeg Web** (the web page).

**Use the API:** send a file to the FFmpeg service's domain with the token from its `AUTH_TOKEN` variable:

```
curl -H "Authorization: Bearer YOUR_TOKEN" -F file=@input.mov https://your-api-domain/video/mp4 -o output.mp4
```

The reply is the converted file. Endpoints: `/video/mp4`, `/video/gif`, `/video/audio`, `/video/frames`, `/audio/mp3`, `/audio/wav`, `/image/jpg`, `/image/resize` and `/media/info`. Interactive documentation is at `/reference`, the OpenAPI document at `/doc` and a version for AI assistants at `/llms.txt`; those three pages and the front page are readable without the token, everything else needs it.

**Use the web page:** open the FFmpeg Web service's domain and sign in with the password in its `WEB_PASSWORD` variable. The page talks to the API for you, so you never paste the token into a browser.

**Memory and plan size:** FFmpeg sizes its thread pools to the host's processor count, and its memory use grows with them, which on Railway's large hosts gets a small service killed on its first video. The start script reads how much memory the service has and sets the thread count, the number of jobs at once and the largest upload to fit it:

| Memory | Threads per job | Jobs at once | Largest upload |
| --- | --- | --- | --- |
| 0.5 GB | 1 | 1 | 32 MB |
| 1 GB | 2 | 1 | 64 MB |
| 2 GB to 3 GB | 4 | 2 | 100 MB |
| 4 GB to 6 GB | 8 | 2 | 100 MB |
| more | 16 | 2 | 100 MB |

The values chosen are printed at the top of the deploy logs. Railway does not always tell a service its limit; when it doesn't, the script sizes for the smallest plan the machine could belong to. Set `FFMPEG_THREADS`, `WORKER_CONCURRENCY` or `MAX_FILE_SIZE` (bytes) on the FFmpeg service to choose your own values. An upload over the limit is refused with a 413 before it is read. Uploads are held in memory while their job runs, so raise the limit only on a service with memory to spare.

**Where files go:** by default nothing is stored: the converted file comes back in the response and the working copy is deleted. To get a link instead, set `STORAGE_MODE=s3` and the `S3_` variables to an S3-compatible bucket with a public address (Cloudflare R2, for example), and call the endpoints with `/url` on the end.

**Secrets:** the API token and the web password are generated at deploy. If you empty either variable the service makes up a new one at boot and prints it in its deploy logs, so neither is ever left open.

**Custom domain:** add it to either service; nothing else needs changing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FFmpeg | `ghcr.io/two-workspaces/ffmpeg:5e455dd` | Web service |
| FFmpeg Web | `ghcr.io/two-workspaces/ffmpeg-web:5e455dd` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | FFmpeg | 3000 | Port the API listens on; the Railway domain and the web page point here. Leave it at 3000. |
| `S3_BUCKET` | FFmpeg | - | Optional, for STORAGE_MODE=s3: bucket name. |
| `S3_REGION` | FFmpeg | - | Optional, for STORAGE_MODE=s3: bucket region (auto for Cloudflare R2). |
| `AUTH_TOKEN` | FFmpeg | (secret) | Generated API token: send it as Authorization: Bearer TOKEN. If you empty it, the service generates another at boot and prints it in the deploy logs. |
| `S3_ENDPOINT` | FFmpeg | - | Optional, for STORAGE_MODE=s3: endpoint of your S3-compatible storage, for example https://ACCOUNT.r2.cloudflarestorage.com. |
| `STORAGE_MODE` | FFmpeg | stateless | stateless returns the converted file in the response. s3 uploads it to your own S3-compatible bucket and returns a URL (set the S3_ variables first). |
| `CACHE_ENABLED` | FFmpeg | false | Optional: true keeps results on the container's disk so a repeated identical conversion is answered without running FFmpeg. The cache is lost on redeploy. |
| `MAX_FILE_SIZE` | FFmpeg | - | Optional: largest upload in bytes. Empty = chosen from the service's memory (32 MB at 0.5 GB, 64 MB at 1 GB, 100 MB above). Uploads are held in memory while a job runs. |
| `S3_PUBLIC_URL` | FFmpeg | - | Optional, for STORAGE_MODE=s3: public base URL of the bucket; returned links start with it. |
| `FFMPEG_THREADS` | FFmpeg | - | Optional: threads per FFmpeg job. Empty = chosen from the service's memory (1 at 0.5 GB up to 16), because FFmpeg's memory use grows with threads. |
| `S3_ACCESS_KEY_ID` | FFmpeg | - | Optional, for STORAGE_MODE=s3: access key id. |
| `WORKER_CONCURRENCY` | FFmpeg | - | Optional: FFmpeg jobs at once. Empty = chosen from the service's memory (1 up to 1 GB, 2 above). |
| `S3_SECRET_ACCESS_KEY` | FFmpeg | (secret) | Optional, for STORAGE_MODE=s3: secret access key. |
| `PORT` | FFmpeg Web | 3000 | Port the web page listens on; its Railway domain points here. Leave it at 3000. |
| `AUTH_TOKEN` | FFmpeg Web | (secret) | The API token, which the web page adds to its requests; leave as is. |
| `BACKEND_URL` | FFmpeg Web | - | The API service over the private network; leave as is. |
| `WEB_PASSWORD` | FFmpeg Web | (secret) | Generated password for the web page; copy it from here to sign in. If you empty it, the service generates another at boot and prints it in the deploy logs. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/login`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ffmpeg)
