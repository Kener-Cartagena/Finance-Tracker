# Setup

This guide covers three ways to run the project:

1. [Local development](#local-development): backend and frontend on your machine.
2. [Docker Compose](#docker-compose): the whole stack in containers.
3. [Windows launcher](#windows-launcher-ledger): double-click start for daily use (see [DESKTOP_LAUNCHER.md](DESKTOP_LAUNCHER.md)).

## Prerequisites

| Tool | Version | Needed for |
|---|---|---|
| Python | 3.11 (3.12 at most, the limit for Django 4.2) | Backend |
| MySQL | 8.x | Backend (local development) |
| Node.js | 24 (the version used in CI and Docker) | Frontend |
| Docker + Docker Compose | recent | Docker option |

`mysqlclient` compiles a C extension. On Linux, install `pkg-config` and `libmysqlclient-dev` (or `default-libmysqlclient-dev`) first. On Windows, pip installs a prebuilt wheel.

## Ports

| Port | Used by |
|---|---|
| `8000` | Backend, local development (`runserver`) |
| `5174` | Frontend, local development (`npm run dev`) |
| `8472` / `3001` | Backend / frontend started by the Windows launcher |
| `8080` | Docker stack (`APP_PORT`) |

These ranges do not overlap, so you can run the development servers, the launcher and the Docker stack at the same time.

## Local development

### 1. Database

```sql
CREATE DATABASE finance_tracker CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'finance'@'localhost' IDENTIFIED BY 'choose-a-password';
GRANT ALL PRIVILEGES ON finance_tracker.* TO 'finance'@'localhost';
-- The test runner creates and drops test_finance_tracker:
GRANT ALL PRIVILEGES ON test_finance_tracker.* TO 'finance'@'localhost';
FLUSH PRIVILEGES;
```

### 2. Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env`. It is git-ignored and is read by `config/settings.py`:

```dotenv
# Django
SECRET_KEY=generate-one          # python -c "import secrets; print(secrets.token_urlsafe(50))"
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_NAME=finance_tracker
DB_USER=finance
DB_PASSWORD=choose-a-password
DB_HOST=localhost
DB_PORT=3306

# JWT (optional, these are the defaults)
ACCESS_TOKEN_LIFETIME_MINUTES=60
REFRESH_TOKEN_LIFETIME_DAYS=7
```

Then:

```bash
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/ (logs in with email)
python manage.py runserver         # → http://localhost:8000
```

Useful URLs:

| URL | What |
|---|---|
| `http://localhost:8000/api/docs/` | Swagger UI |
| `http://localhost:8000/api/redoc/` | ReDoc |
| `http://localhost:8000/api/schema/` | OpenAPI schema |
| `http://localhost:8000/api/health/` | Health check (`{"status": "ok"}`) |
| `http://localhost:8000/admin/` | Django admin |

### 3. Frontend

```bash
cd frontend
npm install
npm run dev                        # → http://localhost:5174
```

`frontend/.env` sets `VITE_API_URL`, the backend base URL used by Axios (default `http://localhost:8000`). The backend already allows CORS from `localhost:5174` and `localhost:3001`.

Production build:

```bash
npm run build                      # output in frontend/dist
```

## Environment variables

### Backend (`backend/.env` or container environment)

| Variable | Required | Default | Description |
|---|---|---|---|
| `SECRET_KEY` | yes | none | Django secret key |
| `DEBUG` | no | `False` | `True` only in development |
| `ALLOWED_HOSTS` | no | `localhost,127.0.0.1` | Comma-separated hostnames |
| `DB_NAME` | yes | none | MySQL database |
| `DB_USER` | yes | none | MySQL user |
| `DB_PASSWORD` | yes | none | MySQL password |
| `DB_HOST` | no | `localhost` | MySQL host |
| `DB_PORT` | no | `3306` | MySQL port |
| `ACCESS_TOKEN_LIFETIME_MINUTES` | no | `60` | Access token lifetime |
| `REFRESH_TOKEN_LIFETIME_DAYS` | no | `7` | Refresh token lifetime |
| `CORS_EXTRA_ORIGINS` | no | empty | Extra allowed origins, added to the built-in `localhost:3001` / `localhost:5174` |
| `CSRF_TRUSTED_ORIGINS` | no | empty | Origins with scheme, needed for the admin login behind a proxy (e.g. `http://localhost:8080`) |
| `DJANGO_MIGRATE` | no | `1` | Docker only: run `migrate` when the container starts |

### Frontend (build time)

| Variable | Default | Description |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8000` | API base URL. An empty value means same origin, which the Docker image uses: nginx proxies `/api`. |

### Docker Compose (root `.env`)

Copy `.env.example` to `.env`. Besides the backend variables above it defines:

| Variable | Default | Description |
|---|---|---|
| `APP_PORT` | `8080` | Host port where nginx is published |
| `DB_ROOT_PASSWORD` | none (required) | MySQL root password |
| `BACKEND_IMAGE` / `FRONTEND_IMAGE` | local build | Use images published by CI, e.g. `ghcr.io/<owner>/finance-tracker-backend:latest` |

## Docker Compose

```bash
cp .env.example .env            # set SECRET_KEY, DB_PASSWORD, DB_ROOT_PASSWORD
docker compose up -d --build
# → http://localhost:8080
```

The stack has three services:

| Service | Image | Notes |
|---|---|---|
| `db` | `mysql:8.4` | utf8mb4, data in the `db_data` volume, no port published to the host |
| `backend` | `backend/Dockerfile` | gunicorn with 3 workers, runs as a non-root user, applies migrations on start, health check on `/api/health/` |
| `frontend` | `frontend/Dockerfile` | nginx serves the SPA and proxies `/api`, `/admin` and `/static` to the backend on the same origin, so no CORS is needed |

Startup order is enforced with health checks: `db` → `backend` → `frontend`.

Common commands:

```bash
docker compose logs -f backend
docker compose exec backend python manage.py createsuperuser
docker compose down          # keep data
docker compose down -v       # also delete the database volume
```

To run the images built by CI instead of building locally, set `BACKEND_IMAGE` and `FRONTEND_IMAGE` in `.env` and use `docker compose pull && docker compose up -d`.

## Running tests

Backend tests use Django's test runner against MySQL, the same as CI:

```bash
cd backend
python manage.py check
python manage.py makemigrations --check --dry-run   # fails if a model change has no migration
python manage.py test --noinput -v 2
```

| Test module | Covers |
|---|---|
| `apps/planning/tests.py` | Period arithmetic, money records and accounts, transfers, dashboard totals, budget summary, paying and reopening planned expenses |
| `apps/users/tests.py` | Logout blacklisting and refresh-token rotation |

The scripts in `tests/` at the repository root are Windows-only integration checks for the launcher. They are not part of CI. See [DESKTOP_LAUNCHER.md](DESKTOP_LAUNCHER.md#tests).

## Windows launcher (Ledger)

Requirements: the backend virtualenv at `backend\venv`, `npm install` already run in `frontend`, and `backend/.env` configured. Then double-click `iniciar.vbs`. Details in [DESKTOP_LAUNCHER.md](DESKTOP_LAUNCHER.md).
