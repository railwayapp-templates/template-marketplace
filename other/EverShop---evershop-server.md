# Deploy EverShop on Railway

Open-source e-commerce store: catalog, checkout, admin panel, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evershop-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evershop-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=evershop)

[EverShop](https://github.com/evershopcommerce/evershop) is an open-source e-commerce platform built with Node.js, React and GraphQL: a storefront with products, variants, categories and collections, cart and checkout with Stripe, PayPal or cash on delivery, customer accounts, coupons, taxes and shipping zones, and an admin panel for orders, shipments, content pages, a blog and page building. This template runs the official image, pinned to a release, on its own Postgres, and creates your admin account on the first boot.

- **Yours from the first second.** EverShop has no web installer: its admin account normally comes from a command line. Here it is created from `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` on the first boot, before anyone can reach the admin panel, and the template never creates a second admin or changes an existing one.
- **Two services.** EverShop (the store, its event worker and its scheduler) and Postgres, which holds the catalogue, customers, orders and sessions. Uploaded product images, files served from the site root and EverShop's config folder sit on a volume, so everything survives redeploys and upgrades.
- **Secrets generated.** The session cookie secret, the four token secrets behind admin and customer sign-in, the order-tracking and cart-recovery link secrets, the admin password and the Postgres password are generated at deploy. EverShop's built-in session secret is a public default; the template replaces it.
- **Rate limits per visitor.** EverShop limits sign-in attempts (8 per 15 minutes) and page and API requests per IP. The template tells it how many proxies Railway puts in front, so the limits apply to each visitor instead of one shared bucket that a stranger could fill.
- **A clear page instead of a crash loop.** If a secret is missing, the store address is malformed, Postgres is unreachable or the service has too little memory, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| EverShop | [two-workspaces/evershop](https://github.com/two-workspaces/evershop) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | evershop | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | EverShop | 3000 | Port EverShop listens on; leave it at 3000. |
| `DB_HOST` | EverShop | - | Postgres host on the private network; wired to the bundled Postgres, leave as is. |
| `DB_NAME` | EverShop | - | Database name; wired to the bundled Postgres, leave as is. |
| `DB_PORT` | EverShop | - | Postgres port; leave as is. |
| `DB_USER` | EverShop | (secret) | Database user; wired to the bundled Postgres, leave as is. |
| `DB_SSLMODE` | EverShop | disable | Postgres is reached over Railway's private network, so without TLS; leave as is. |
| `ADMIN_EMAIL` | EverShop | admin@example.com | Email you sign in to /admin with. The admin account is created from it on the first boot only, while the database has no admin. |
| `DB_PASSWORD` | EverShop | (secret) | Database password; wired to the bundled Postgres, leave as is. |
| `COOKIE_SECRET` | EverShop | (secret) | Signs session cookies; generated at deploy. Changing it signs everyone out. |
| `ADMIN_FULLNAME` | EverShop | Store Admin | Name shown on the admin account, first boot only. |
| `ADMIN_PASSWORD` | EverShop | (secret) | Password of the admin account (12+ characters), generated at deploy and used on the first boot only. |
| `JWT_ADMIN_SECRET` | EverShop | (secret) | Signs admin API tokens; generated at deploy. |
| `EVERSHOP_HOME_URL` | EverShop | - | Full address of the store, used in links, the sitemap and image URLs. On a custom domain, set it to https://your-domain and redeploy. |
| `JWT_CUSTOMER_SECRET` | EverShop | (secret) | Signs customer tokens; generated at deploy. |
| `JWT_ADMIN_REFRESH_SECRET` | EverShop | (secret) | Signs admin refresh tokens; generated at deploy. |
| `CART_RECOVERY_TOKEN_SECRET` | EverShop | (secret) | Signs abandoned-cart recovery links; generated at deploy. |
| `JWT_CUSTOMER_REFRESH_SECRET` | EverShop | (secret) | Signs customer refresh tokens; generated at deploy. |
| `ORDER_TRACKING_TOKEN_SECRET` | EverShop | (secret) | Signs the order-tracking links guests get; generated at deploy. Changing it breaks links already sent. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/evershop-server)
