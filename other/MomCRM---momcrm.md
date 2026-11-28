# Deploy MomCRM on Railway

Open-source CRM with tickets, invoicing and a customer portal.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/momcrm)

## About

MomCRM is an open-source CRM for teams that look after customers. It keeps customers and contacts, support tickets opened by email or from a customer portal, invoices and payments, projects and a knowledge base in one place. It is built with Laravel and React and is MIT licensed.

MomCRM is a Laravel app that needs four things to run: a web server, a queue worker, a scheduler and a MySQL database. This template sets up all four, plus a bucket for uploaded files, and connects them over Railway's private network. Before each deploy the app updates its database and, the first time, creates your account from the email address you give. The password of that account is generated: copy ADMIN_PASSWORD from the MomCRM service's variables to sign in, then change it in the app. Emails are only written to the logs until you set MAIL_MAILER to smtp and fill in the SMTP variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MomCRM | [momcrm/momcrm](https://github.com/momcrm/momcrm) | Web service |
| Worker | [momcrm/momcrm](https://github.com/momcrm/momcrm) | Worker |
| MySQL | `mysql:8` | Database |
| Scheduler | [momcrm/momcrm](https://github.com/momcrm/momcrm) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | MomCRM | 8080 | Port the web server listens on. It matches the public networking port. |
| `APP_KEY` | MomCRM | - | Key that encrypts sessions and stored secrets. Never change it: stored secrets would become unreadable. |
| `APP_URL` | MomCRM | - | Address people open the app at. Change it when you add your own domain. |
| `DB_HOST` | MomCRM | - | Host of the MySQL service, on the private network. |
| `DB_PORT` | MomCRM | - | Port of the MySQL service. |
| `APP_NAME` | MomCRM | MomCRM | Name shown in the browser tab and in emails. |
| `MAIL_HOST` | MomCRM | - | SMTP server to send email through, such as smtp.postmarkapp.com. Needed when MAIL_MAILER is smtp. |
| `MAIL_PORT` | MomCRM | 587 | Port of the SMTP server. |
| `AWS_BUCKET` | MomCRM | - | Bucket that holds uploaded files. |
| `ADMIN_EMAIL` | MomCRM | - | Email address of the first account, which you sign in with. |
| `DB_DATABASE` | MomCRM | - | Database of the MySQL service. |
| `DB_PASSWORD` | MomCRM | (secret) | Password of the MySQL service. |
| `DB_USERNAME` | MomCRM | (secret) | User of the MySQL service. |
| `MAIL_MAILER` | MomCRM | log | How email is sent. log only writes emails to the logs; smtp sends them through the SMTP server. |
| `AWS_ENDPOINT` | MomCRM | - | S3 endpoint of the bucket. |
| `DB_CONNECTION` | MomCRM | mysql | Database driver. It also tells the build to install PHP's MySQL extension. |
| `MAIL_PASSWORD` | MomCRM | (secret) | Password for the SMTP server. Needed when MAIL_MAILER is smtp. |
| `MAIL_USERNAME` | MomCRM | (secret) | Username for the SMTP server. Needed when MAIL_MAILER is smtp. |
| `ADMIN_PASSWORD` | MomCRM | (secret) | Password of the first account. Copy it from the service's variables to sign in, then change it in the app. |
| `ADMIN_LAST_NAME` | MomCRM | User | Last name of the first account. |
| `FILESYSTEM_DISK` | MomCRM | s3 | Where uploaded files are kept: s3 is the bucket. |
| `TRUSTED_PROXIES` | MomCRM | * | Lets the app trust Railway's proxy, so it knows requests arrive over HTTPS. |
| `ADMIN_FIRST_NAME` | MomCRM | Admin | First name of the first account. |
| `AWS_ACCESS_KEY_ID` | MomCRM | - | Access key of the bucket. |
| `MAIL_FROM_ADDRESS` | MomCRM | - | Address emails are sent from. |
| `AWS_DEFAULT_REGION` | MomCRM | - | Region of the bucket. |
| `AWS_SECRET_ACCESS_KEY` | MomCRM | (secret) | Secret key of the bucket. |
| `RAILPACK_PHP_EXTENSIONS` | MomCRM | gd,pcntl,zip | Extra PHP extensions the build installs. |
| `RAILPACK_SKIP_MIGRATIONS` | MomCRM | true | The pre-deploy command already updates the database, so the start script skips it. |
| `APP_KEY` | Worker | - | Same key as the MomCRM service. |
| `APP_URL` | Worker | - | Address of the MomCRM service, used for links in emails. |
| `DB_HOST` | Worker | - | Host of the MySQL service, on the private network. |
| `DB_PORT` | Worker | - | Port of the MySQL service. |
| `APP_NAME` | Worker | - | Same name as the MomCRM service. |
| `MAIL_HOST` | Worker | - | Same SMTP server as the MomCRM service. |
| `MAIL_PORT` | Worker | - | Same SMTP port as the MomCRM service. |
| `AWS_BUCKET` | Worker | - | Bucket that holds uploaded files. |
| `DB_DATABASE` | Worker | - | Database of the MySQL service. |
| `DB_PASSWORD` | Worker | (secret) | Password of the MySQL service. |
| `DB_USERNAME` | Worker | (secret) | User of the MySQL service. |
| `MAIL_MAILER` | Worker | - | Same way of sending email as the MomCRM service. |
| `AWS_ENDPOINT` | Worker | - | S3 endpoint of the bucket. |
| `DB_CONNECTION` | Worker | mysql | Database driver. It also tells the build to install PHP's MySQL extension. |
| `MAIL_PASSWORD` | Worker | (secret) | Same SMTP password as the MomCRM service. |
| `MAIL_USERNAME` | Worker | (secret) | Same SMTP username as the MomCRM service. |
| `FILESYSTEM_DISK` | Worker | s3 | Where uploaded files are kept: s3 is the bucket. |
| `AWS_ACCESS_KEY_ID` | Worker | - | Access key of the bucket. |
| `MAIL_FROM_ADDRESS` | Worker | - | Same sender address as the MomCRM service. |
| `AWS_DEFAULT_REGION` | Worker | - | Region of the bucket. |
| `AWS_SECRET_ACCESS_KEY` | Worker | (secret) | Secret key of the bucket. |
| `RAILPACK_PHP_EXTENSIONS` | Worker | gd,pcntl,zip | Extra PHP extensions the build installs. |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB. |
| `APP_KEY` | Scheduler | - | Same key as the MomCRM service. |
| `APP_URL` | Scheduler | - | Address of the MomCRM service, used for links in emails. |
| `DB_HOST` | Scheduler | - | Host of the MySQL service, on the private network. |
| `DB_PORT` | Scheduler | - | Port of the MySQL service. |
| `APP_NAME` | Scheduler | - | Same name as the MomCRM service. |
| `MAIL_HOST` | Scheduler | - | Same SMTP server as the MomCRM service. |
| `MAIL_PORT` | Scheduler | - | Same SMTP port as the MomCRM service. |
| `AWS_BUCKET` | Scheduler | - | Bucket that holds uploaded files. |
| `DB_DATABASE` | Scheduler | - | Database of the MySQL service. |
| `DB_PASSWORD` | Scheduler | (secret) | Password of the MySQL service. |
| `DB_USERNAME` | Scheduler | (secret) | User of the MySQL service. |
| `MAIL_MAILER` | Scheduler | - | Same way of sending email as the MomCRM service. |
| `AWS_ENDPOINT` | Scheduler | - | S3 endpoint of the bucket. |
| `DB_CONNECTION` | Scheduler | mysql | Database driver. It also tells the build to install PHP's MySQL extension. |
| `MAIL_PASSWORD` | Scheduler | (secret) | Same SMTP password as the MomCRM service. |
| `MAIL_USERNAME` | Scheduler | (secret) | Same SMTP username as the MomCRM service. |
| `FILESYSTEM_DISK` | Scheduler | s3 | Where uploaded files are kept: s3 is the bucket. |
| `AWS_ACCESS_KEY_ID` | Scheduler | - | Access key of the bucket. |
| `MAIL_FROM_ADDRESS` | Scheduler | - | Same sender address as the MomCRM service. |
| `AWS_DEFAULT_REGION` | Scheduler | - | Region of the bucket. |
| `AWS_SECRET_ACCESS_KEY` | Scheduler | (secret) | Secret key of the bucket. |
| `RAILPACK_PHP_EXTENSIONS` | Scheduler | gd,pcntl,zip | Extra PHP extensions the build installs. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `php artisan config:cache && php artisan queue:work`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Start command:** `php artisan config:cache && php artisan schedule:work`

**Category:** Other · **Languages:** PHP, TypeScript, Blade, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/momcrm)
