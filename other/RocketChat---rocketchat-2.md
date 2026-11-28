# Deploy Rocket.Chat on Railway

Rocket.Chat team chat on MongoDB, admin set at deploy, sign-up off

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rocketchat-2)

## About

[Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) is open-source team chat: channels, threads, direct messages, file sharing and integrations, with web, desktop and mobile apps. This template runs Rocket.Chat 9.0.0 on Railway the way upstream's Docker Compose setup does, with the admin account set at deploy.

Rocket.Chat needs MongoDB running as a replica set (it reads MongoDB's oplog for real-time updates), and that's where most self-hosted setups go wrong. Here MongoDB 8.2 runs as a one-node replica set with authentication: the replica set key file comes from a generated variable, and the first start initiates the set with the service's private address, so Rocket.Chat connects over Railway's private network. NATS runs next to it, as in upstream's compose file.

A new Rocket.Chat shows a setup wizard and lets anyone register. This template creates the admin from `ADMIN_USERNAME`, the generated `ADMIN_PASS` and your email on the first start, marks the wizard as done and turns the registration form off. Add people under Administration, Users, or send invite links. Uploaded files are stored on a volume.

Before publishing I tested it on Railway. `/api/info` answered, the API returned 401 without a login, and a registration attempt was refused with "User registration is disabled". The admin signed in through the REST API with the admin role, created a channel, posted a message and uploaded a file, and both read back. Then I restarted all three services at once, which caught a problem in my first version: Rocket.Chat started before MongoDB was ready, exited ("Topology is closed") and the deploy failed. Rocket.Chat now restarts inside its container until MongoDB answers; after the restart the admin signed in and the message and the file were still there.

Idle, Rocket.Chat used about 0.7 GB of RAM, MongoDB 0.4 GB and NATS almost nothing, roughly $11 a month on Railway's usage pricing. That fits a trial account's limits only barely, so a Hobby plan is the comfortable minimum for a team.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NATS | `nats:2.11-alpine` | Database |
| MongoDB | `mongo:8.2` | Database |
| Rocket.Chat | `rocketchat/rocket.chat:9.0.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGO_KEYFILE` | MongoDB | - | Replica set key file contents (generated) |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB admin password (generated) |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB admin user |
| `PORT` | Rocket.Chat | 3000 | Port Railway routes to |
| `ROOT_URL` | Rocket.Chat | - | Public URL; set your custom domain here if you add one |
| `MONGO_URL` | Rocket.Chat | - | MongoDB over the private network |
| `ADMIN_PASS` | Rocket.Chat | - | Its password (generated) |
| `ADMIN_EMAIL` | Rocket.Chat | - | Your email, for the admin account |
| `TRANSPORTER` | Rocket.Chat | - | NATS over the private network, as in upstream's compose file |
| `DEPLOY_METHOD` | Rocket.Chat | docker | Deploy method reported to Rocket.Chat |
| `ADMIN_USERNAME` | Rocket.Chat | (secret) | Admin account, created on the first start |
| `ROCKETCHAT_URL` | Rocket.Chat | - | Open this and sign in with ADMIN_USERNAME and ADMIN_PASS |
| `DEPLOY_PLATFORM` | Rocket.Chat | railway | Deploy platform reported to Rocket.Chat |
| `FILE_UPLOAD_STORAGE_PATH` | Rocket.Chat | /app/uploads | Uploads go to the volume |
| `OVERWRITE_SETTING_Show_Setup_Wizard` | Rocket.Chat | completed | Skip the setup wizard: the admin is created from ADMIN_* |
| `OVERWRITE_SETTING_FileUpload_Storage_Type` | Rocket.Chat | FileSystem | Store uploads on the volume |
| `OVERWRITE_SETTING_Accounts_RegistrationForm` | Rocket.Chat | Disabled | No self sign-up; add people under Administration > Users or with invite links |
| `OVERWRITE_SETTING_FileUpload_FileSystemPath` | Rocket.Chat | /app/uploads | Upload directory on the volume |

## Configuration

- **Start command:** `nats-server --addr :: --port 4222`
- **Start command:** `/bin/bash -c '
KEY=/data/db/railway-keyfile
printf "%s" "$MONGO_KEYFILE" > "$KEY" && chmod 400 "$KEY" && chown 999:999 "$KEY"
docker-entrypoint.sh mongod --replSet rs0 --bind_ip_all --ipv6 --keyFile "$KEY" &
pid=$!
auth="-u $MONGO_INITDB_ROOT_USERNAME -p $MONGO_INITDB_ROOT_PASSWORD --authenticationDatabase admin"
until mongosh --quiet $auth --eval "db.adminCommand({ ping: 1 })" >/dev/null 2>&1; do sleep 2; done
mongosh --quiet $auth --eval "try { rs.status() } catch (e) { rs.initiate({ _id: \"rs0\", members: [{ _id: 0, host: \"$RAILWAY_PRIVATE_DOMAIN:27017\" }] }); print(\"[railway] replica set rs0 initiated\") }"
wait $pid'`
- **Volume:** `/data/db`
- **Start command:** `/bin/sh -c 'trap "kill \$pid 2>/dev/null; wait \$pid; exit 0" TERM INT; while true; do node main.js & pid=$!; wait $pid; echo "[railway] Rocket.Chat stopped; starting it again in 5 s"; sleep 5; done'`
- **Healthcheck:** `/api/info`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/uploads`

**Category:** Other · **Tags:** rocket.chat, rocketchat, team-chat, slack-alternative, chat, mongodb

[View on Railway →](https://railway.com/deploy/rocketchat-2)
