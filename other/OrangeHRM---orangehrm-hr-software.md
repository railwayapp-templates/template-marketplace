# Deploy OrangeHRM on Railway

Manage employees, leave, time, hiring and reviews in your own HR system.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/orangehrm-hr-software)

## About

![OrangeHRM logo](https://raw.githubusercontent.com/orangehrm/orangehrm/refs/heads/main/web/images/ohrm_logo.png)

OrangeHRM is an open source **human resource management system** used by small and mid-sized organizations around the world. It keeps employee records in one place and covers leave management, time and attendance, recruitment, performance reviews, an employee directory, expense claims and reports, with a self-service portal for staff and a mobile app. OrangeHRM Starter is licensed under GPL-3.0, and version 5.9 is the current release. This template runs the official OrangeHRM image with MySQL 9.4 on Railway. BambooHR's published plans start around $10 per employee per month, with a flat minimum for small teams. OrangeHRM on Railway costs about $10–15/month no matter how many employees you add.

---

HR data is among the most sensitive data a company holds. Hosted HR suites charge per employee and keep that data on their servers. OrangeHRM gives you the core HR workflows on infrastructure you control, at a flat cost.

**Employee records (PIM).** Personal details, contact information, job titles, employment status, salary, qualifications, emergency contacts, dependents, immigration documents and attachments.

**Leave management.** Leave types, entitlements, holidays, work weeks, approval workflows and leave calendars, with requests and approvals from employee self-service.

**Time and attendance.** Timesheets per project and activity, punch in and punch out, and attendance reports.

**Recruitment.** Job vacancies, candidate tracking, interviews and hiring workflows.

**Performance.** Key performance indicators, review cycles, self-reviews and reviewer ratings.

**Directory, claims and buzz.** A searchable company directory with an org chart, expense claims, and Buzz, a simple internal social feed.

**Admin and reports.** User roles, organization structure, locations, nationalities, and custom reports on any employee data.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OrangeHRM | `orangehrm/orangehrm:latest` | Web service |
| MySQL | `mysql:9.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | OrangeHRM | 80 | HTTP listening port |
| `ORANGEHRM_DATABASE_HOST` | OrangeHRM | - | MySQL internal hostname |
| `ORANGEHRM_DATABASE_NAME` | OrangeHRM | - | Database name |
| `ORANGEHRM_DATABASE_USER` | OrangeHRM | (secret) | Database username |
| `ORANGEHRM_DATABASE_PASSWORD` | OrangeHRM | (secret) | Database password |
| `MYSQLHOST` | MySQL | - | MySQL internal hostname |
| `MYSQLPORT` | MySQL | 3306 | MySQL service port |
| `MYSQLUSER` | MySQL | root | Default MySQL root username |
| `MYSQL_URL` | MySQL | - | Internal MySQL connection string |
| `MYSQLDATABASE` | MySQL | - | Database name reference variable |
| `MYSQLPASSWORD` | MySQL | (secret) | MySQL password reference |
| `MYSQL_DATABASE` | MySQL | railway | Default database name created |
| `MYSQL_PUBLIC_URL` | MySQL | - | Public MySQL connection URL |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root user password credential |

## Configuration

- **Start command:** `/bin/sh -c 'a2dismod mpm_event mpm_worker 2>/dev/null; a2enmod mpm_prefork; apache2-foreground'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/orangehrm`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/orangehrm-hr-software)
