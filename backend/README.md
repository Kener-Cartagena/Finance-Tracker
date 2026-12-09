# Ledger — Backend

Django 4.2 + Django REST Framework API for the Ledger finance tracker: JWT authentication, MySQL, and amounts in lempiras (HNL) and US dollars (USD).

## Quick start

```bash
python -m venv venv
venv\Scripts\activate              # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
# create .env in this folder (template in ../docs/SETUP.md) and the MySQL database
python manage.py migrate
python manage.py runserver         # → http://localhost:8000  ·  docs at /api/docs/
```

Tests (need MySQL):

```bash
python manage.py test --noinput -v 2
```

## Layout

```
config/          settings (django-environ), root URLs, pagination, /api/health/
apps/
  users/         email-login user, register / login / refresh / logout / me / change-password
  accounts/      accounts, transfers, currency helpers, MoneyRecordSerializerMixin
  incomes/       income CRUD
  expenses/      expense CRUD + categories
  investments/   investment CRUD + types
  goals/         goals + atomic contributions
  planning/      budget plan, plan items, upcoming expenses, period engine
  dashboard/     read-only aggregations for charts
Dockerfile       multi-stage image (gunicorn, non-root, WhiteNoise)
entrypoint.sh    runs migrations on start (DJANGO_MIGRATE=1)
```

## Documentation

- [Setup and environment variables](../docs/SETUP.md)
- [Architecture](../docs/ARCHITECTURE.md)
- [API reference](../docs/API.md)
- [Authentication](../docs/AUTHENTICATION.md)
- [Currency and accounts](../docs/CURRENCY_AND_ACCOUNTS.md)
- [Budget planning](../docs/PLANNING.md)
- [Goals](../docs/GOALS.md)
- [Design decisions](../docs/DECISIONS.md)
