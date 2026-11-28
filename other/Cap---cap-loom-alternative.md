# Deploy Cap on Railway

Record your screen and share video links from your own server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-loom-alternative)

## About

![Cap logo](https://github.com/CapSoftware.png)

Cap is an open source **screen recorder and async video platform**, built as an alternative to Loom. Record your screen, camera and microphone with the Cap desktop app for macOS, Windows or Linux, and get a share link the moment you stop. Viewers watch in the browser, leave comments and reactions, and read transcripts. Cap's web app is AGPL-3.0 licensed with about 25,000 GitHub stars, and desktop 0.6.3 shipped in November 2026. This template runs the full self-hosted stack on Railway: the Cap web app, the FFmpeg media server, MySQL and a private Railway Bucket for recordings, with every secret generated for you. Loom Business costs $18 per user per month billed monthly, and Loom's free plan stops at 25 videos of 5 minutes. Cap on Railway costs about $10–20/month for the whole team, with no per-seat fees.

---

Async video replaces a lot of meetings: a two-minute walkthrough explains a bug, a design or a sprint update better than a long message. Hosted recorders charge for every person who records, cap free plans, and keep every video on their servers. Self-hosted Cap gives the same workflow with recordings in a bucket you own.

**Instant Mode.** Cap uploads while you record and hands you a link as soon as you stop, ready to paste into Slack, email or a ticket.

**Studio Mode.** Record locally, then polish in the desktop editor with backgrounds, zooms, trimming and captions before you share or export.

**Share pages.** Every video gets a page on your domain with playback, comments, emoji reactions and a view count.

**Desktop apps.** Native recorders for macOS, Windows and Linux. Point them at your server under **Settings, Cap Server URL** and new recordings upload to your Railway project.

**Teams.** Organizations, shared spaces and folders keep recordings tidy, and sign-ups can be limited to your company's email domain.

**Your storage.** Recordings live in the Railway Bucket, MySQL holds metadata, and the encryption key for stored credentials is generated per deploy.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cap-web | `ghcr.io/capsoftware/cap-web@sha256:8ee4cbd3fd87f88f538831aed06c954c525db9c2426a62abeaf0ca307c5e1ce9` | Web service |
| media-server | `ghcr.io/capsoftware/cap-media-server@sha256:d47944a3744f30e0e0a36b184e24ca99b2723618580ffe97853af2b6a08abde4` | Worker |
| MySQL | `mysql:8.0.46@sha256:7dcddc01f13bab2f15cde676d44d01f61fc9f99fe7785e86196dfc07d358ae2b` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | cap-web | 3000 | Port Next.js listens on; the public domain routes here. |
| `WEB_URL` | cap-web | - | Public HTTPS URL of Cap; also the bucket's allowed CORS origin. |
| `HOSTNAME` | cap-web | :: | Bind address; :: listens on IPv4 and IPv6 for the private network. |
| `DATABASE_URL` | cap-web | - | Private MySQL connection URL, referenced from the MySQL service. |
| `NEXTAUTH_URL` | cap-web | - | Auth callback base URL; must equal WEB_URL. |
| `S3_PATH_STYLE` | cap-web | false | false: Railway Buckets use virtual-hosted-style URLs. |
| `CAP_AWS_BUCKET` | cap-web | - | Real S3 bucket name, referenced from the Railway Bucket. |
| `CAP_AWS_REGION` | cap-web | - | Bucket region, referenced from the Railway Bucket. |
| `NEXTAUTH_SECRET` | cap-web | (secret) | Generated session signing secret; changing it logs everyone out. |
| `MEDIA_SERVER_URL` | cap-web | - | Private URL of the FFmpeg media server. |
| `CAP_AWS_ACCESS_KEY` | cap-web | - | Bucket access key, referenced from the Railway Bucket. |
| `CAP_AWS_SECRET_KEY` | cap-web | (secret) | Bucket secret key, referenced from the Railway Bucket. |
| `S3_PUBLIC_ENDPOINT` | cap-web | - | S3 endpoint used in presigned upload and playback URLs. |
| `S3_INTERNAL_ENDPOINT` | cap-web | - | S3 endpoint cap-web uses for its own storage calls. |
| `DATABASE_ENCRYPTION_KEY` | cap-web | - | Generated 32-byte hex key that encrypts stored credentials; never change it. |
| `WORKFLOW_LOCAL_DATA_DIR` | cap-web | /app/apps/web/.workflow-data | Volume path for durable background-job state (recording processing). |
| `MEDIA_SERVER_WEBHOOK_URL` | cap-web | - | Private URL the media server reports job progress to. |
| `MEDIA_SERVER_WEBHOOK_SECRET` | cap-web | (secret) | Generated secret shared with media-server to sign job calls. |
| `PORT` | media-server | 3456 | Media server HTTP port on the private network (3456). |
| `MEDIA_SERVER_WEB_ORIGIN` | media-server | - | Cap's public URL, referenced from cap-web; trusted media origin. |
| `MEDIA_SERVER_WEBHOOK_SECRET` | media-server | (secret) | Shared job secret, referenced from cap-web. |
| `MYSQLHOST` | MySQL | - | MySQL private hostname. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port (3306). |
| `MYSQLUSER` | MySQL | - | Application user, for other services and the Data tab. |
| `MYSQL_URL` | MySQL | - | Full private connection URL that cap-web references. |
| `MYSQL_USER` | MySQL | (secret) | Application user (cap), created on first boot. |
| `MYSQLDATABASE` | MySQL | - | Database name, for other services and the Data tab. |
| `MYSQLPASSWORD` | MySQL | (secret) | Application user password, for other services and the Data tab. |
| `MYSQL_DATABASE` | MySQL | cap | Database Cap uses (cap), created on first boot. |
| `MYSQL_PASSWORD` | MySQL | (secret) | Generated password for the cap user. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Generated MySQL root password. |

## Configuration

- **Start command:** `node -e 'const e=process.env,fs=require("fs"),d=e.WORKFLOW_LOCAL_DATA_DIR||"/app/apps/web/.workflow-data";if(process.getuid()===0){fs.mkdirSync(d,{recursive:true});fs.chownSync(d,1001,1001);process.setgroups([1001]);process.setgid(1001);process.setuid(1001);console.log("[railway] workflow data in "+d+", running as uid "+process.getuid())}try{const{S3Client:C,PutBucketCorsCommand:P}=require("/app/node_modules/.pnpm/node_modules/@aws-sdk/client-s3");new C({endpoint:e.S3_INTERNAL_ENDPOINT,region:e.CAP_AWS_REGION,forcePathStyle:e.S3_PATH_STYLE==="true",credentials:{accessKeyId:e.CAP_AWS_ACCESS_KEY||"",secretAccessKey:e.CAP_AWS_SECRET_KEY||""}}).send(new P({Bucket:e.CAP_AWS_BUCKET,CORSConfiguration:{CORSRules:[{AllowedOrigins:[e.WEB_URL],AllowedMethods:["GET","HEAD","PUT","POST"],AllowedHeaders:["*"],ExposeHeaders:["ETag"],MaxAgeSeconds:3600}]}})).then(()=>console.log("[railway] bucket CORS set for "+e.WEB_URL),x=>console.error("[railway] bucket CORS not set: "+x.name+" "+x.message))}catch(x){console.error("[railway] bucket CORS skipped: "+x.message)}e.HOSTNAME="::";require("/app/apps/web/server.js")'`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/apps/web/.workflow-data`
- **Healthcheck:** `/health`
- **Start command:** `docker-entrypoint.sh mysqld --max_connections=1000 --default-authentication-plugin=mysql_native_password --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/cap-loom-alternative)
