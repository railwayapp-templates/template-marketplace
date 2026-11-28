# Deploy Twenty on Railway

Twenty CRM with worker, owner set at deploy, Postgres, Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/twenty-3)

## About

Twenty is an open-source CRM, a modern alternative to Salesforce and HubSpot. It tracks companies, people and opportunities, syncs email and calendars, and lets you add custom objects, fields, views and workflows. Everything is available through GraphQL and REST APIs.

Twenty runs as a web server plus a background worker. It stores records in PostgreSQL, uses Redis for cache and job queues, and keeps uploaded files in storage that both processes can reach. In production it needs fixed secrets, Redis that never evicts queued jobs, and a pinned version, because Twenty migrates the database on start. On a fresh install, whoever opens the URL first creates the workspace and becomes admin.

This template creates your owner account and workspace at deploy, and runs Twenty with a worker, PostgreSQL, Redis and a Railway Bucket on Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| twenty-worker | `twentycrm/twenty:v2.62.2` | Worker |
| twenty | `twentycrm/twenty:v2.62.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.12` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | twenty-worker | - | Redis for cache and job queues, private network (auto-configured) |
| `APP_SECRET` | twenty-worker | (secret) | Signs logins (generated). Never change after first deploy |
| `SERVER_URL` | twenty-worker | - | Public URL of Twenty (auto-configured) |
| `STORAGE_TYPE` | twenty-worker | - | Store files in the Railway Bucket so the server and worker share them |
| `ENCRYPTION_KEY` | twenty-worker | - | Encrypts saved secrets such as connected account tokens (generated). Never change after first deploy |
| `PG_DATABASE_URL` | twenty-worker | - | Postgres over the private network (auto-configured) |
| `STORAGE_S3_NAME` | twenty-worker | - | Bucket name (auto-configured) |
| `STORAGE_S3_REGION` | twenty-worker | - | Bucket region (auto-configured) |
| `TELEMETRY_ENABLED` | twenty-worker | false | Turn off Twenty's usage telemetry |
| `STORAGE_S3_ENDPOINT` | twenty-worker | - | Bucket endpoint (auto-configured) |
| `DISABLE_DB_MIGRATIONS` | twenty-worker | true | Migrations run on the twenty service |
| `STORAGE_S3_ACCESS_KEY_ID` | twenty-worker | - | Bucket access key (auto-configured) |
| `STORAGE_S3_SECRET_ACCESS_KEY` | twenty-worker | (secret) | Bucket secret key (auto-configured) |
| `DISABLE_CRON_JOBS_REGISTRATION` | twenty-worker | true | Cron jobs are registered by the twenty service |
| `PORT` | twenty | 3000 | Port Twenty listens on |
| `NODE_PORT` | twenty | - | Same as PORT |
| `REDIS_URL` | twenty | - | Redis for cache and job queues, private network (auto-configured) |
| `APP_SECRET` | twenty | (secret) | Signs logins (generated). Never change after first deploy |
| `SERVER_URL` | twenty | - | Public URL of Twenty (auto-configured) |
| `ADMIN_EMAIL` | twenty | - | Email of the owner account, created on first start. You log in with it |
| `STORAGE_TYPE` | twenty | s3 | Store files in the Railway Bucket so the server and worker share them |
| `ADMIN_PASSWORD` | twenty | (secret) | Owner password (generated). Read it here after deploy |
| `ENCRYPTION_KEY` | twenty | - | Encrypts saved secrets such as connected account tokens (generated). Never change after first deploy |
| `WORKSPACE_NAME` | twenty | My workspace | Name of the workspace created on first start |
| `PG_DATABASE_URL` | twenty | - | Postgres over the private network (auto-configured) |
| `STORAGE_S3_NAME` | twenty | - | Bucket name (auto-configured) |
| `TWENTY_SETUP_JS` | twenty | const base='http://127.0.0.1:'+(process.env.NODE_PORT||3000);const sleep=ms=>new Promise(r=>setTimeout(r,ms));async function gql(path,query,variables,token){const h={'content-type':'application/json',origin:process.env.SERVER_URL};if(token)h.authorization='Bearer '+token;const r=await fetch(base+path,{method:'POST',headers:h,body:JSON.stringify({query,variables})});return r.json()}async function api(query,variables,token){let r=await gql('/metadata',query,variables,token);if(r.errors&&/Cannot query field|Unknown argument/.test(r.errors[0].message))r=await gql('/graphql',query,variables,token);return r}(async()=>{for(;;){try{const r=await fetch(base+'/healthz');if(r.ok)break}catch(e){}await sleep(3000)}const e=process.env.ADMIN_EMAIL,p=process.env.ADMIN_PASSWORD;let r=await api('mutation($email:String!,$password:String!){signUp(email:$email,password:$password){tokens{accessOrWorkspaceAgnosticToken{token}}}}',{email:e,password:p});if(r.errors){console.log('owner-setup: skipped: '+r.errors[0].message);return}const t1=r.data.signUp.tokens.accessOrWorkspaceAgnosticToken.token;r=await api('mutation($input:SignUpInNewWorkspaceInput){signUpInNewWorkspace(input:$input){loginToken{token}}}',{input:{displayName:process.env.WORKSPACE_NAME||'My workspace'}},t1);if(r.errors){console.log('owner-setup: workspace failed: '+r.errors[0].message);return}r=await api('mutation($loginToken:String!,$origin:String!){getAuthTokensFromLoginToken(loginToken:$loginToken,origin:$origin){tokens{accessOrWorkspaceAgnosticToken{token}}}}',{loginToken:r.data.signUpInNewWorkspace.loginToken.token,origin:process.env.SERVER_URL});if(r.errors){console.log('owner-setup: login failed: '+r.errors[0].message);return}const t2=r.data.getAuthTokensFromLoginToken.tokens.accessOrWorkspaceAgnosticToken.token;r=await api('mutation{activateWorkspace(data:{}){id activationStatus}}',{},t2);console.log('owner-setup: '+(r.errors?'activation failed: '+r.errors[0].message:'workspace '+r.data.activateWorkspace.activationStatus))})().catch(err=>console.log('owner-setup: error: '+err.message)); | Creates the owner account and workspace on first start so nobody else can claim the instance. Do not change |
| `STORAGE_S3_REGION` | twenty | - | Bucket region (auto-configured) |
| `TELEMETRY_ENABLED` | twenty | false | Turn off Twenty's usage telemetry |
| `STORAGE_S3_ENDPOINT` | twenty | - | Bucket endpoint (auto-configured) |
| `STORAGE_S3_ACCESS_KEY_ID` | twenty | - | Bucket access key (auto-configured) |
| `STORAGE_S3_SECRET_ACCESS_KEY` | twenty | (secret) | Bucket secret key (auto-configured) |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |

## Configuration

- **Start command:** `yarn worker:prod`
- **Start command:** `/bin/sh -c "printenv TWENTY_SETUP_JS > /tmp/owner-setup.js; node /tmp/owner-setup.js & exec /app/entrypoint.sh node dist/main"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/twenty-3)
