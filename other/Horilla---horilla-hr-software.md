# Deploy Horilla on Railway

Manage employees, attendance, leave, payroll and hiring in one app.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/horilla-hr-software)

## About

![Horilla logo](https://raw.githubusercontent.com/horilla-opensource/horilla/2.0/static/images/ui/horilla-sticker-round.png)

Horilla is an open source **human resource management system (HRMS)** built with Django. It covers the whole employee lifecycle in one app: recruitment, onboarding, employee records, attendance and time tracking, leave, payroll, performance reviews, assets, an HR helpdesk, projects and timesheets, and offboarding. It is LGPL-2.1 licensed with about 1,500 GitHub stars, and 2.4.0 shipped in November 2026. This template builds Horilla's stable 2.0 branch on Railway with PostgreSQL and Redis, creates the first administrator from generated credentials, and blocks the unauthenticated setup wizard. BambooHR's plans start around $10 per employee per month. Horilla on Railway costs about $10–15/month for any number of employees.

---

HR data lives in spreadsheets until a team grows, and then hosted HR suites charge for every employee every month. Horilla gives small and mid-sized companies the main HR modules in one system, on infrastructure you control, at a flat cost.

**Employees.** Profiles, documents, contracts, job history, work types, shifts, departments and an org chart.

**Recruitment.** Job postings, a candidate pipeline with stages, interviews, skill zones and a careers page.

**Onboarding and offboarding.** Checklists and tasks for new hires and leavers, with exit interviews and asset return.

**Attendance.** Check-in and check-out, biometric device integration, overtime, late arrivals and early departures.

**Leave.** Leave types, policies, accruals, balances, holidays and approval workflows.

**Payroll.** Salary structures, allowances, deductions, tax brackets, loans and payslips.

**Performance.** Objectives and key results, 360 feedback, review periods and bonus points.

**Assets and helpdesk.** Assign company assets to employees and run an HR ticket desk.

**Projects and timesheets.** Projects, tasks and time logs per employee.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| horilla | [gridalpha/horilla-railway](https://github.com/gridalpha/horilla-railway) | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password |
| `PORT` | horilla | 8000 | Gunicorn listening port |
| `DEBUG` | horilla | False | Django debug mode, off in production |
| `REDIS_URL` | horilla | - | Redis cache connection string |
| `TIME_ZONE` | horilla | UTC | Timezone for attendance and payroll |
| `SECRET_KEY` | horilla | (secret) | Django signing key, keep stable |
| `HORILLA_ENV` | horilla | production | Enables the production security gate |
| `DATABASE_URL` | horilla | - | Postgres connection string |
| `DB_INIT_PASSWORD` | horilla | (secret) | Guards the demo-data loader |
| `HORILLA_ADMIN_EMAIL` | horilla | - | Administrator employee record email |
| `HORILLA_ADMIN_PASSWORD` | horilla | (secret) | First administrator password |
| `HORILLA_ADMIN_USERNAME` | horilla | (secret) | First administrator login |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/media`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/horilla-hr-software)
