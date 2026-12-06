# Library Management System (Django + PostgreSQL)

A starter project implementing books and individual copies, barcode-based checkout/return, roles, reservations, late fines, email reminders, dashboard charts, and same-genre recommendations.

## 1. Requirements
- Python 3.10+
- PostgreSQL 14+
- A mail account / SMTP credentials for reminders
- A USB barcode scanner works as keyboard input (keyboard-wedge scanner). The barcode desk is also usable manually.

## 2. Run locally
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env   # Windows; on macOS/Linux use: cp .env.example .env
```
Create a PostgreSQL database named `library_db`, then set `DATABASE_URL` in `.env`. Export the variables in `.env` into your shell (or use your IDE's environment configuration). This project intentionally does not load `.env` automatically.

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000/ and log in. Django admin is at `/admin/`.

## 3. Create roles
Create users in Django admin, then create a `MemberProfile` for each user and choose ADMIN, LIBRARIAN, or MEMBER. For staff who need catalog/checkout access, also set Django's `is_staff=True` so they can use admin. The app's role decorator controls librarian/admin actions. Superusers bypass role checks.
- ADMIN / LIBRARIAN: add books, add copies, barcode desk, view all loans.
- MEMBER: browse, reserve, view own loans.
The dashboard is available to authenticated users. Configure user email addresses for reminders.

## 4. Barcode checkout and return
Open `/barcode/`. Scan the copy's barcode. Enter the member's Django username for checkout. Leave username blank to return the scanned copy. A scanner that sends Enter after the barcode submits the form; otherwise click Process barcode.

## 5. Fines and reminders
Default loan period is 14 days; fine is ₹5/day, capped at ₹500. Change `LOAN_DAYS`, `DAILY_FINE`, and `MAX_FINE` in the environment.
Run daily (for example via cron, Azure Functions timer, or a scheduled job):
```bash
python manage.py refresh_library
```
This refreshes open-loan fine amounts and emails members whose books are due in two days. Configure SMTP environment variables. For production, schedule this command once daily; do not run it on every web request.

## 6. Azure deployment outline
1. Create an Azure Database for PostgreSQL Flexible Server and a database.
2. Create an Azure App Service (Linux, Python runtime). Configure startup command:
   `gunicorn library_project.wsgi:application --bind=0.0.0.0:8000`
3. In App Service > Configuration, set `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS=<your-app>.azurewebsites.net`, and `DATABASE_URL` using the PostgreSQL connection string. Add SMTP variables. Use a strong secret and require SSL for database connections.
4. Deploy this folder using GitHub Actions or `az webapp up`.
5. Run migrations during release/startup deployment:
   `python manage.py migrate`
6. Collect static files during build/release:
   `python manage.py collectstatic --noinput`
7. Set up a daily Azure scheduled job / Azure Functions timer to run:
   `python manage.py refresh_library`
8. Enable HTTPS, backups, monitoring, and restrict database network access to the App Service.

## 7. Important production hardening
This is a learning-project starter, not a fully audited production system. Before real library use, add automated tests, audit logs, pagination, stronger member self-registration, reservation queue allocation for multiple copies, email retry/error tracking, fine payment workflow, rate limiting, and database backup/restore drills. The current reservation fulfillment marks the oldest waiting reservation fulfilled when a copy is returned; staff should physically hold that copy for the member.
