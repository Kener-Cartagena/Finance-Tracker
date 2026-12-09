# 💰 Ledger — Finance Tracker

[![CI/CD](https://github.com/Kener-Cartagena/Finance-Tracker/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Kener-Cartagena/Finance-Tracker/actions/workflows/ci.yml)

Full-stack personal finance manager built with Django REST Framework, JWT authentication and a React dashboard. It tracks money in **lempiras (HNL) and US dollars (USD)** and turns each pay period into a concrete plan: what is already committed and how much is left to spend.

## Main features

- **Accounts and transfers:** bank accounts, digital wallets and cash, each in its own currency, with live balances and transfers that can convert between currencies.
- **Incomes, expenses and investments:** CRUD with filters, search and ordering. Every record stores its currency and the exchange rate in effect on its date.
- **Two currencies:** totals are always reported in lempiras. USD records use their own stored rate, so history does not change when you update the current rate.
- **Budget plan:** biweekly, monthly, weekly or every-N-days periods with fixed expenses, savings and investment lines (fixed amount or % of income). From these it computes the money you can still spend freely, in total and per day.
- **Upcoming and emergency expenses:** known future payments are reserved in the plan. Paying one creates the real expense, and you can undo it.
- **Goals:** savings or spending goals with atomic contributions and progress tracking.
- **Dashboard:** income, expenses, savings rate, spending by category, monthly trend and investment breakdown for any date range.
- **Authentication:** email login, JWT access and refresh tokens with rotation and blacklisting, and every query scoped to the logged-in user.
- **Delivery:** Docker Compose stack (MySQL, gunicorn and nginx), GitHub Actions CI with a smoke test, images published to GHCR, and grouped Dependabot updates.
- **Windows launcher:** a double-click launcher (`iniciar.vbs`) that starts the app in isolation and lets you shut it down from the UI.

## Architecture at a glance

```
React SPA (frontend/)  ──REST/JSON + JWT──▶  Django REST API (backend/)  ──▶  MySQL 8
   Vite · Tailwind · Recharts                     DRF · SimpleJWT · drf-spectacular
```

- **Backend** (`backend/`): Django 4.2 project with one app per domain under `backend/apps/` (`users`, `accounts`, `incomes`, `expenses`, `investments`, `goals`, `planning`, `dashboard`).
- **Frontend** (`frontend/`): React 18 single-page application that talks to the API at `/api/`.
- **Layering:** `models.py` (data) → `serializers.py` (validation) → `views.py` (HTTP only) → `services.py` (business logic, aggregations and transactions).
- **Data isolation:** every queryset is filtered by `request.user`, and the user is injected on save, never read from the request body.

Full details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start

### Option A: Docker (whole stack)

```bash
cp .env.example .env        # fill in SECRET_KEY, DB_PASSWORD and DB_ROOT_PASSWORD
docker compose up -d --build
# → http://localhost:8080
```

### Option B: local development

```bash
# Backend (terminal 1)
cd backend
python -m venv venv
venv\Scripts\activate                 # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
# create backend/.env (template in docs/SETUP.md) and the MySQL database
python manage.py migrate
python manage.py runserver            # → http://localhost:8000

# Frontend (terminal 2)
cd frontend
npm install
npm run dev                           # → http://localhost:5174
```

Interactive API docs: <http://localhost:8000/api/docs/>.

Environment variables, database setup, tests and the Windows launcher are covered in [docs/SETUP.md](docs/SETUP.md).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, Django 4.2, Django REST Framework 3.15, SimpleJWT, django-filter, drf-spectacular |
| Database | MySQL 8 (utf8mb4) |
| Frontend | React 18, Vite 5, Tailwind CSS 3, Recharts, Axios, React Router 6, Day.js, Lucide |
| Delivery | Docker (gunicorn + WhiteNoise, nginx), GitHub Actions, GHCR, Dependabot |

## Documentation

| Document | Contents |
|---|---|
| [docs/SETUP.md](docs/SETUP.md) | Prerequisites, environment variables, local and Docker setup, running tests |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Project structure, layering, data model, frontend structure |
| [docs/API.md](docs/API.md) | Conventions, pagination, filters and the full endpoint reference |
| [docs/AUTHENTICATION.md](docs/AUTHENTICATION.md) | Registration, JWT lifetime, rotation, blacklist, frontend token refresh |
| [docs/CURRENCY_AND_ACCOUNTS.md](docs/CURRENCY_AND_ACCOUNTS.md) | HNL/USD model, exchange rates, account balances and transfers |
| [docs/PLANNING.md](docs/PLANNING.md) | Budget periods, plan items, the free-spending calculation, upcoming expenses |
| [docs/GOALS.md](docs/GOALS.md) | Goals, contributions and their effect on the balance |
| [docs/CI_CD.md](docs/CI_CD.md) | GitHub Actions pipeline, Docker images, GHCR, Dependabot |
| [docs/DESKTOP_LAUNCHER.md](docs/DESKTOP_LAUNCHER.md) | `iniciar.vbs`, `ledger_proc.py`, Job Objects and the shutdown endpoint |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Design decisions and their rationale |
