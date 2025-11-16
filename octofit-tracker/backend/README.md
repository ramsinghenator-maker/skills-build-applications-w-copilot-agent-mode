# OctoFit Tracker - Backend

This folder contains the Django backend for the OctoFit Tracker app.

## Python virtual environment
We use a project-specific venv at `octofit-tracker/backend/venv`. To create and activate it (done for you already in this repo), run:

```bash
# create virtualenv (only when not already created)
python3 -m venv octofit-tracker/backend/venv

# install dependencies
octofit-tracker/backend/venv/bin/python -m pip install --upgrade pip setuptools wheel
octofit-tracker/backend/venv/bin/python -m pip install -r octofit-tracker/backend/requirements.txt

# run Django dev server
octofit-tracker/backend/venv/bin/python octofit-tracker/backend/manage.py runserver 0.0.0.0:8000
```

Don't change directories in the dev container; use the full paths above instead.

## Notes
- Database defaults to SQLite for quick development. The `djongo` package is included to allow switching to MongoDB if desired but we use Django ORM.
- To create an admin user:

```bash
octofit-tracker/backend/venv/bin/python octofit-tracker/backend/manage.py createsuperuser
```
