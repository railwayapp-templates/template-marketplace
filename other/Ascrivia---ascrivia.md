# Deploy Ascrivia on Railway

A private writing and reading app: co-writing, critiques, a shared library

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ascrivia)

## About

**A private writing and reading app for the friends you already write with.** Bring a manuscript over from Scrivener or Word, share a chapter with your critique partner, or open a room and watch a co-writer’s words appear as they type. When a book is done, the circle reads it in the library, beside each other’s books and your own EPUBs, PDFs and comics, in an e-reader made for phones. Your circle runs in your own Railway account. Only the person running it needs a Railway account. Everyone else joins by invite.

![Ascrivia writing room with the manuscript binder and chapter editor](https://raw.githubusercontent.com/jviars/ascrivia/main/docs/screenshots/write.webp)

**Write.** The writing room keeps the manuscript's binder, notes and research beside the page, with today's word goal above it.

**Read.** The e-reader on a phone sets pages like a printed book, searches inside the book, and keeps your page colors, text size and typeface in Themes & Settings.

| A chapter's first page | Search inside the book | Themes & Settings |
| :---: | :---: | :---: |
| ![The reader on a phone: a chapter's first page, set justified like a printed book, with the book's title above it and the page number below](https://raw.githubusercontent.com/jviars/ascrivia/main/docs/screenshots/reader-page.webp) | ![Search in the reader: matches for a word, each with its chapter and the words around it, over the page](https://raw.githubusercontent.com/jviars/ascrivia/main/docs/screenshots/reader-search.webp) | ![Themes and Settings over a dark page: text size, the Paper, Sepia, Night and Theme page colors, three typefaces and page turns](https://raw.githubusercontent.com/jviars/ascrivia/main/docs/screenshots/reader-settings.webp) |

**Share.** Finished books go on the circle's shelf in the Library, beside your own EPUBs, PDFs and comics, with a series stacked as one card.

![The Library: books to continue reading, then the circle's published books beside your own, with a series stacked as one card](https://raw.githubusercontent.com/jviars/ascrivia/main/docs/screenshots/library.webp)

[Explore Ascrivia](https://ascrivia.com/) · [Setup guide](https://ascrivia.com/docs/getting-started/set-up-on-railway/)

1. Click **Deploy**. Railway creates the app, its Postgres database, and its sign-in service. It generates a unique setup code and secrets for your circle.
2. When the app is ready, open the URL on the `ascrivia` service. In Railway, go to **ascrivia → Variables** and reveal `ASCRIVIA_SETUP_CODE`. Use it to name your circle and create its owner account. Save the recovery keys shown during setup.
3. Go to **Settings → People**, create an invite link, and send it to your friends. A circle is designed for roughly 3–15 writers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| db | `ghcr.io/jviars/ascrivia-db:pg17` | Database |
| auth | `public.ecr.aws/supabase/gotrue:v2.197.0` | Database |
| ascrivia | `ghcr.io/jviars/ascrivia:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | db | postgres | Database used by Ascrivia and its sign-in service. |
| `POSTGRES_HOST` | db | /var/run/postgresql | Local Unix socket directory used inside the database container. |
| `POSTGRES_PORT` | db | 5432 | Port Postgres listens on over Railway private networking. |
| `POSTGRES_PASSWORD` | db | (secret) | Generated database password shared with the app and sign-in service. Keep it stable across deploys. |
| `GOTRUE_JWT_AUD` | auth | authenticated | Audience used for authenticated session tokens. |
| `GOTRUE_JWT_EXP` | auth | 3600 | Lifetime of an access token in seconds. |
| `GOTRUE_API_HOST` | auth | :: | Listen on the private network, including IPv6. |
| `GOTRUE_API_PORT` | auth | 9999 | Private HTTP port for the authentication service. |
| `GOTRUE_SITE_URL` | auth | - | Public circle address used for authentication links. |
| `API_EXTERNAL_URL` | auth | - | Public authentication route forwarded by the Ascrivia app. |
| `GOTRUE_DB_DRIVER` | auth | postgres | Use PostgreSQL for accounts and sessions. |
| `GOTRUE_JWT_SECRET` | auth | (secret) | Reference to the app’s generated session-signing secret. |
| `GOTRUE_DISABLE_SIGNUP` | auth | true | Restrict account creation to Ascrivia’s setup and invite flows. |
| `GOTRUE_MAILER_OTP_EXP` | auth | 86400 | Time in seconds before a one-time authentication link expires. |
| `GOTRUE_URI_ALLOW_LIST` | auth | - | Allow authentication redirects back to this circle. |
| `GOTRUE_DB_DATABASE_URL` | auth | - | Private database connection for the dedicated sign-in role. |
| `GOTRUE_JWT_ADMIN_ROLES` | auth | service_role | Role used by the app for sign-in administration. |
| `GOTRUE_MAILER_AUTOCONFIRM` | auth | true | Confirm accounts created through the circle’s onboarding flows. |
| `GOTRUE_PASSWORD_MIN_LENGTH` | auth | (secret) | Minimum length for account passwords. |
| `GOTRUE_EXTERNAL_EMAIL_ENABLED` | auth | true | Allow email addresses as sign-in identifiers. |
| `GOTRUE_EXTERNAL_PHONE_ENABLED` | auth | false | Keep phone-number sign-in disabled. |
| `GOTRUE_JWT_DEFAULT_GROUP_NAME` | auth | authenticated | Default role for signed-in writers. |
| `GOTRUE_EXTERNAL_ANONYMOUS_USERS_ENABLED` | auth | false | Require an account to join the circle. |
| `PORT` | ascrivia | 8080 | HTTP port for the writing app. Railway routes public HTTPS traffic here. |
| `APP_URL` | ascrivia | - | Public HTTPS address generated by Railway for this circle. |
| `JWT_SECRET` | ascrivia | (secret) | Generated per circle. Signs sessions and derives encryption keys. Keep it stable across deploys. |
| `DATABASE_URL` | ascrivia | - | Private Postgres connection, assembled from database service variables. |
| `FILES_BUCKET` | ascrivia | - | Name of this circle's files bucket, where images and books are kept. |
| `FILES_REGION` | ascrivia | - | Region of the files bucket. |
| `FILES_ENDPOINT` | ascrivia | - | Address of the files bucket. |
| `SUPABASE_AUTH_URL` | ascrivia | - | Private URL of this circle’s sign-in service. |
| `ASCRIVIA_SETUP_CODE` | ascrivia | - | Generated owner setup code. Reveal it in Railway Variables when setting up a new circle. |
| `FILES_ACCESS_KEY_ID` | ascrivia | - | Key the app uses to reach the files bucket. |
| `FILES_SECRET_ACCESS_KEY` | ascrivia | (secret) | Secret for the files bucket's key. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/ascrivia)
