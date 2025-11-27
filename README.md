# Django Blog Site

A simple Django project showcasing a small blog application with front and backend functionalities.

## Overview

- Project created with Django 5.2.8 (per `settings.py` comments).
- Single app: `blog_app`.
- Models: `Post` (title, content, author, created_at) and `Student` (name, email, enrollment_date, department).
- Default database: SQLite (`db.sqlite3` in the project root).
- Admin site is enabled, and both models are registered in `admin.py`.

## Project Structure

- `manage.py` - Django management script
- `blog_site/` - Django project config (settings, urls, wsgi, asgi)
- `blog_app/` - Main app with models, admin registration, and views
- `db.sqlite3` - SQLite database file (created after running migrations)

## Requirements

- Python 3.11+ (Django 5.2+ typically requires newer Python versions)
- Django 5.2.8

## Setup (Windows PowerShell)

1. Create and activate a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install Django (matching version used to generate the project):

```powershell
pip install django==5.2.8
```

3. Apply migrations:

```powershell
python manage.py migrate
```

4. Create a superuser to access the admin site:

```powershell
python manage.py createsuperuser
```

5. Run the development server:

```powershell
python manage.py runserver
```

Open http://127.0.0.1:8000/admin/ and log in with the admin user to manage Blog Posts and Students.
