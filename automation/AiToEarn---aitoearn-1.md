# Deploy AiToEarn on Railway

AI content publishing and social media scheduling, password protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aitoearn-1)

## About

[AiToEarn](https://github.com/yikart/AiToEarn) is an open source (MIT) platform for creating content with AI and publishing it to social media. Plan, schedule and publish posts to TikTok, YouTube, Instagram, Facebook, Threads, X, Pinterest, LinkedIn, Bilibili and more from one workspace.

This is a community template. It is not maintained by the AiToEarn team.

AiToEarn needs a web app, two backend services, MongoDB running as a replica set, Redis and S3-compatible storage. This template sets up all of them on Railway's private network and generates every password for you. There is nothing to fill in before you deploy.

The open source edition of AiToEarn has no login page: anyone who can open the site is the administrator. This template puts a password in front of it, so only you can get in.

**First login**

1. Wait until all seven services show as active, usually a minute or two.
2. Open the public URL of the **Gateway** service.
3. Sign in as `admin`. The password is in **Gateway → Variables → `ADMIN_PASSWORD`**.

To change the password, edit `ADMIN_PASSWORD` and redeploy Gateway.

**Connect your accounts**

Publishing needs either your own developer app credentials for each social platform or an AiToEarn relay API key. AI features need an API key for a model provider. Add both in the app's configuration panel. They are saved on the volumes and survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gateway | `nginx:1.29-alpine` | Web service |
| Web | `aitoearn/aitoearn-web:20260709-e48981e` | Worker |
| RustFS | `rustfs/rustfs:1.0.5` | Database |
| Redis | `redis:7.2-alpine` | Database |
| AI | `aitoearn/aitoearn-ai:20261106-5723de43` | Database |
| MongoDB | `mongo:8` | Database |
| Server | `aitoearn/aitoearn-server:20261106-5723de43` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gateway | 8080 | Port this service listens on. Keep the default. |
| `AI_HOST` | Gateway | - | Private address of the AI service. Set for you. |
| `S3_HOST` | Gateway | - | Private address of the file storage. Set for you. |
| `WEB_HOST` | Gateway | - | Private address of the web app. Set for you. |
| `NGINX_CONF` | Gateway | resolver ${NGINX_LOCAL_RESOLVERS} valid=10s;
map $http_upgrade $conn_up { default upgrade; '' ''; }
server {
  listen ${PORT};
  listen [::]:${PORT};
  server_tokens off;
  client_max_body_size 500m;
  proxy_http_version 1.1;
  proxy_buffering off;
  proxy_request_buffering off;
  proxy_read_timeout 3600s;
  proxy_send_timeout 3600s;
  proxy_set_header Host $http_host;
  proxy_set_header X-Real-IP $http_x_real_ip;
  proxy_set_header X-Forwarded-For $http_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto https;
  proxy_set_header X-Forwarded-Host $http_host;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection $conn_up;
  set $web ${WEB_HOST};
  set $api ${SERVER_HOST};
  set $ai ${AI_HOST};
  set $s3 ${S3_HOST};
  location = /_nhealth { return 200 ok; }
  location ~ ^/api/(ai|agent)/ { rewrite ^/api/(.*)$ /$1 break; proxy_pass http://$ai:3010; }
  location /api/ { rewrite ^/api/(.*)$ /$1 break; proxy_pass http://$api:3002; }
  location /oss/ {
    limit_except GET { deny all; }
    rewrite ^/oss/(.*)$ /aitoearn/$1 break;
    add_header Content-Security-Policy sandbox always;
    add_header X-Content-Type-Options nosniff always;
    proxy_set_header Host $http_host;
    proxy_set_header Connection '';
    proxy_set_header Authorization '';
    proxy_pass http://$s3:9000;
  }
  location /aitoearn/ {
    add_header Content-Security-Policy sandbox always;
    add_header X-Content-Type-Options nosniff always;
    proxy_set_header Host $http_host;
    proxy_set_header Connection '';
    proxy_set_header Authorization '';
    proxy_pass http://$s3:9000;
  }
  location / {
    auth_basic AiToEarn;
    auth_basic_user_file /etc/nginx/htpasswd;
  proxy_set_header Host $http_host;
  proxy_set_header X-Real-IP $http_x_real_ip;
  proxy_set_header X-Forwarded-For $http_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto https;
  proxy_set_header X-Forwarded-Host $http_host;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection $conn_up;
    proxy_set_header Authorization '';
    proxy_pass http://$web:3000;
  }
}
 | Routing and password protection rules. Keep the default. |
| `SERVER_HOST` | Gateway | - | Private address of the main API. Set for you. |
| `ADMIN_PASSWORD` | Gateway | (secret) | Password you use to open AiToEarn. Generated for you. |
| `ADMIN_USERNAME` | Gateway | (secret) | User name you use to open AiToEarn. |
| `NGINX_ENTRYPOINT_LOCAL_RESOLVERS` | Gateway | 1 | Lets nginx find the other services. Keep the default. |
| `PORT` | Web | 3000 | Port this service listens on. Keep the default. |
| `WEB_JS` | Web | const c=require('crypto'),b=x=>Buffer.from(JSON.stringify(x)).toString('base64url'),n=Math.floor(Date.now()/1000),p=b({alg:'HS256',typ:'JWT'})+'.'+b({id:process.env.ADMIN_USER_ID,mail:'admin@aitoearn.local',name:'Admin',iat:n,exp:n+315360000});process.env.AUTO_LOGIN_TOKEN=p+'.'+c.createHmac('sha256',process.env.AUTH_SECRET).update(p).digest('base64url');delete process.env.AUTH_SECRET;process.argv[1]='/app/server.js';require('/app/server.js') | Startup script for the web app. Keep the default. |
| `HOSTNAME` | Web | :: | Network interface to listen on. Keep the default. |
| `AUTH_SECRET` | Web | (secret) | Signs login tokens. Generated for you. |
| `ADMIN_USER_ID` | Web | - | ID of the administrator account. Generated for you. |
| `RUSTFS_ACCESS_KEY` | RustFS | - | Storage access key. Generated for you. |
| `RUSTFS_SECRET_KEY` | RustFS | (secret) | Storage secret key. Generated for you. |
| `RUSTFS_CONSOLE_ENABLE` | RustFS | false | Turns the storage admin console on or off. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for you. |
| `PORT` | AI | 3010 | Port this service listens on. Keep the default. |
| `BOOT_JS` | AI | - | Startup script that writes the settings file. Keep the default. |
| `S3_HOST` | AI | - | Private address of the file storage. Set for you. |
| `CONFIG_URL` | AI | https://raw.githubusercontent.com/yikart/AiToEarn/5723de436173a92e5c17989a4032cd9a7b2b1d27/project/aitoearn-backend/apps/aitoearn-ai/config/config.yaml | Default settings file, downloaded on first start. |
| `MONGO_HOST` | AI | - | Private address of MongoDB. Set for you. |
| `MONGO_USER` | AI | (secret) | MongoDB user name. Set for you. |
| `PUBLIC_URL` | AI | - | Public address of your AiToEarn site. Set for you. |
| `REDIS_HOST` | AI | - | Private address of Redis. Set for you. |
| `AUTH_SECRET` | AI | (secret) | Signs login tokens. Generated for you. |
| `SERVER_HOST` | AI | - | Private address of the main API. Set for you. |
| `S3_ACCESS_KEY` | AI | - | Storage access key. Set for you. |
| `S3_SECRET_KEY` | AI | (secret) | Storage secret key. Set for you. |
| `INTERNAL_TOKEN` | AI | (secret) | Lets the services trust each other. Generated for you. |
| `MONGO_PASSWORD` | AI | (secret) | MongoDB password. Set for you. |
| `REDIS_PASSWORD` | AI | (secret) | Redis password. Generated for you. |
| `MONGO_REPLICA_KEY` | MongoDB | - | Internal key for the MongoDB replica set. Generated for you. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB password. Generated for you. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB user name. Keep the default. |
| `PORT` | Server | 3002 | Port this service listens on. Keep the default. |
| `AI_HOST` | Server | - | Private address of the AI service. Set for you. |
| `BOOT_JS` | Server | const fs=require('fs'),crypto=require('crypto'),Y=require('yaml'),e=process.env,F='/data/config.yaml'
const retry=async(n,f)=>{for(let i=1;;i++)try{return await f()}catch(x){if(i>60)throw x;console.log(`waiting for ${n}: ${x.message}`);await new Promise(r=>setTimeout(r,3000))}}
const get=async()=>{const r=await fetch(e.CONFIG_URL);if(!r.ok)throw new Error('HTTP '+r.status);return r.text()}
const uri=`mongodb://${e.MONGO_USER}:${e.MONGO_PASSWORD}@${e.MONGO_HOST}:27017/?authSource=admin&directConnection=true`
const redis={host:e.REDIS_HOST,port:6379,username:'default',password:e.REDIS_PASSWORD}
const s3={region:'us-east-1',accessKeyId:e.S3_ACCESS_KEY,secretAccessKey:e.S3_SECRET_KEY,bucketName:'aitoearn',endpoint:`http://${e.S3_HOST}:9000`,cdnEndpoint:`${e.PUBLIC_URL}/oss`,signExpires:300,forcePathStyle:true,publicEndpoint:e.PUBLIC_URL,provider:'s3'}
const fix=o=>{for(const k in o)if(o[k]&&typeof o[k]==='object')fix(o[k]);else if(typeof o[k]==='string')o[k]=o[k].replace(/^https?:\/\/(localhost(:\d+)?|[^/]+\.up\.railway\.app)(?=\/api\/)/,e.PUBLIC_URL)}
async function config(){
const first=!fs.existsSync(F),cfg=Y.parse(first?await retry('default config',get):fs.readFileSync(F,'utf8'))
if(first)cfg.logger.console.level='info'
Object.assign(cfg,{auth:{secret:e.AUTH_SECRET,internalToken:e.INTERNAL_TOKEN},redis,redlock:{redis,ttl:300,retryDelay:1000,retryCount:3},mongodb:{uri,dbName:'aitoearn'},assets:s3})
if(e.APP_NAME==='aitoearn-server'){cfg.aiClient={baseUrl:`http://${e.AI_HOST}:3010`,token:e.INTERNAL_TOKEN};cfg.channel.channelDb={uri,dbName:'aitoearn_channel'}}
else cfg.serverClient={baseUrl:`http://${e.SERVER_HOST}:3002`}
fix(cfg);fs.writeFileSync(F,Y.stringify(cfg,{aliasDuplicateObjects:false}),{mode:0o600})}
async function init(){
const m=require('mongoose');await retry('MongoDB',()=>m.connect(uri,{dbName:'aitoearn',serverSelectionTimeoutMS:5000}))
const _id=new m.Types.ObjectId(e.ADMIN_USER_ID),now=new Date(),mail='admin@aitoearn.local'
const h=crypto.createHash('sha256').update(mail).digest('hex').slice(0,16)
const code=parseInt(crypto.createHash('sha256').update(String(_id)).update('aitoearn'+h).digest('hex').slice(0,6),16).toString(36).slice(-5).toUpperCase().padStart(5,'0')
await retry('replica set',()=>m.connection.collection('user').updateOne({_id},{$setOnInsert:{name:'Admin',mail,status:1,userType:'CREATOR',isDelete:false,score:0,usedStorage:0,storage:{total:524288000},locale:'en-US',popularizeCode:code,createdAt:now,updatedAt:now}},{upsert:true}))
await m.disconnect()
const S=require('@aws-sdk/client-s3'),c=new S.S3Client({region:'us-east-1',endpoint:s3.endpoint,forcePathStyle:true,credentials:{accessKeyId:s3.accessKeyId,secretAccessKey:s3.secretAccessKey}}),Bucket='aitoearn'
await retry('object storage',()=>c.send(new S.CreateBucketCommand({Bucket})).catch(x=>{if(!/BucketAlready/.test(x.name))throw x}))
await c.send(new S.PutBucketPolicyCommand({Bucket,Policy:JSON.stringify({Version:'2012-10-17',Statement:[{Effect:'Allow',Principal:'*',Action:'s3:GetObject',Resource:`arn:aws:s3:::${Bucket}/*`}]})}))}
config().then(()=>e.APP_NAME==='aitoearn-server'&&init()).then(()=>{console.log('AiToEarn boot complete');process.exit(0)},x=>{console.error(x);process.exit(1)})
 | Startup script that writes the settings file. Keep the default. |
| `S3_HOST` | Server | - | Private address of the file storage. Set for you. |
| `CONFIG_URL` | Server | https://raw.githubusercontent.com/yikart/AiToEarn/5723de436173a92e5c17989a4032cd9a7b2b1d27/project/aitoearn-backend/apps/aitoearn-server/config/config.yaml | Default settings file, downloaded on first start. |
| `MONGO_HOST` | Server | - | Private address of MongoDB. Set for you. |
| `MONGO_USER` | Server | (secret) | MongoDB user name. Set for you. |
| `PUBLIC_URL` | Server | - | Public address of your AiToEarn site. Set for you. |
| `REDIS_HOST` | Server | - | Private address of Redis. Set for you. |
| `AUTH_SECRET` | Server | (secret) | Signs login tokens. Generated for you. |
| `ADMIN_USER_ID` | Server | - | ID of the administrator account. Generated for you. |
| `S3_ACCESS_KEY` | Server | - | Storage access key. Set for you. |
| `S3_SECRET_KEY` | Server | (secret) | Storage secret key. Set for you. |
| `INTERNAL_TOKEN` | Server | (secret) | Lets the services trust each other. Generated for you. |
| `MONGO_PASSWORD` | Server | (secret) | MongoDB password. Set for you. |
| `REDIS_PASSWORD` | Server | (secret) | Redis password. Generated for you. |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /etc/nginx/templates && printf "%s" "$NGINX_CONF" > /etc/nginx/templates/default.conf.template && printf "%s:{PLAIN}%s\n" "$ADMIN_USERNAME" "$ADMIN_PASSWORD" > /etc/nginx/htpasswd && exec /docker-entrypoint.sh nginx -g "daemon off;"'`
- **Healthcheck:** `/_nhealth`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'cd /app && exec node -e "$WEB_JS"'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'mkdir -p /data/redis && chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data/redis'`
- **Start command:** `/bin/sh -c 'cd /app && node -e "$BOOT_JS" && exec pm2-runtime start apps/aitoearn-ai/src/main.js --name aitoearn-ai -- -c /data/config.yaml'`
- **Healthcheck:** `/health`
- **Start command:** `/bin/bash -c 'printf "%s" "$MONGO_REPLICA_KEY" > /etc/mongo-keyfile && chmod 400 /etc/mongo-keyfile && chown mongodb:mongodb /etc/mongo-keyfile && { ( until mongosh --quiet -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --eval "try { rs.status().ok } catch (e) { rs.initiate({ _id: \"rs0\", members: [{ _id: 0, host: \"127.0.0.1:27017\" }] }).ok }" >/dev/null 2>&1; do sleep 3; done; echo "replica set ready" ) & } ; exec docker-entrypoint.sh mongod --replSet rs0 --keyFile /etc/mongo-keyfile --bind_ip_all --ipv6 --wiredTigerCacheSizeGB 0.25'`
- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c 'cd /app && node -e "$BOOT_JS" && exec pm2-runtime start apps/aitoearn-server/src/main.js --name aitoearn-server -- -c /data/config.yaml'`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/aitoearn-1)
