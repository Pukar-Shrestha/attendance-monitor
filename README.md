# Odoo 20 Staff Attendance Monitor

Standalone Odoo 20 addon for recording employee check-ins and check-outs,
breaks, lateness, early departures, and overtime.

## Repository contents

- `addons/staff_attendance_monitor/` - installable Odoo addon (depends on `hr`)
- `docs/` - attendance cases and business-logic guide
- `diagrams/` - attendance architecture and use-case diagrams
- `docker-compose.yml` - local Odoo and PostgreSQL development environment

## Run locally

Set both passwords in the shell before starting the services:

```powershell
$env:POSTGRES_PASSWORD = "choose-a-database-password"
$env:ODOO_ADMIN_PASSWORD = "choose-an-odoo-master-password"
docker compose up -d
```

Open `http://localhost:8070`, create a database, and install **Staff Attendance
Monitor** from the Apps screen. The compose file mounts the addon directory
automatically.

The compose setup is intended for local development. Do not expose it directly
to the internet.

This Compose project creates its own PostgreSQL and filestore volumes. It will
not show databases stored by another Odoo Compose project; use that project's
Odoo URL to access its existing databases.
