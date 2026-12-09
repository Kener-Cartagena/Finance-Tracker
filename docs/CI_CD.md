# CI/CD

Workflow: `.github/workflows/ci.yml` (**CI/CD**).

## Triggers

| Event | Jobs |
|---|---|
| Pull request (any branch) | backend, frontend, docker |
| Push to `main` | backend, frontend, docker, **publish** |
| Tag `v*` | backend, frontend, docker, **publish** (semver tags) |
| Manual (`workflow_dispatch`) | backend, frontend, docker |

Concurrency: one run per branch. A new push to a pull request cancels the run in progress for it. Runs on `main` are never cancelled.

## Jobs

```
backend ──┐
          ├──▶ docker ──▶ publish (push only)
frontend ─┘
```

### backend: Django tests

- Ubuntu with a `mysql:8.4` service container. Python 3.11 with a pip cache.
- Steps:
  1. `python manage.py check`
  2. `python manage.py makemigrations --check --dry-run`: fails if a model change is missing its migration.
  3. `python manage.py test --noinput -v 2`

### frontend: build

- Node 24 with an npm cache: `npm ci` and then `npm run build`.

### docker: build and smoke test

1. Builds both images with Buildx, using the GitHub Actions cache.
2. Starts the full stack from `.env.example` with a random `SECRET_KEY`: `docker compose up --wait`.
3. Smoke test through nginx on `localhost:8080`:
   - `/api/health/` returns `"ok"`
   - `/` serves the SPA (`<div id="root">`)
   - `/login` works as an SPA route (nginx fallback)
   - `/static/admin/css/base.css` is served (WhiteNoise through the proxy)
   - `/api/auth/me/` without a token returns `401`
4. Prints `docker compose logs` on failure and always tears down with `docker compose down -v`.

### publish: GitHub Container Registry

Runs only on pushes (to `main` or `v*` tags), after `docker` passes. Builds and pushes:

- `ghcr.io/<owner>/finance-tracker-backend`
- `ghcr.io/<owner>/finance-tracker-frontend`

| Tag | When |
|---|---|
| `latest` | Push to the default branch |
| `sha-<short sha>` | Every push |
| `1.2.3`, `1.2` | Tag `v1.2.3` |

Uses the built-in `GITHUB_TOKEN` with `packages: write`. No extra secrets are needed.

## Deploying the published images

On any Docker host:

```dotenv
# .env
BACKEND_IMAGE=ghcr.io/<owner>/finance-tracker-backend:latest
FRONTEND_IMAGE=ghcr.io/<owner>/finance-tracker-frontend:latest
```

```bash
docker compose pull
docker compose up -d
```

Migrations run automatically when the backend container starts (`DJANGO_MIGRATE=1`). With several backend replicas, set it to `0` and run `python manage.py migrate` as a separate step.

The frontend image is built with an empty `VITE_API_URL`, so it calls `/api` on its own origin and nginx proxies to `BACKEND_URL` (default `http://backend:8000`). To serve the API from a different domain, rebuild with `--build-arg VITE_API_URL=https://api.example.com` and add the frontend origin to `CORS_EXTRA_ORIGINS`.

## Docker images

| Image | Build | Runtime |
|---|---|---|
| Backend | `python:3.11-slim-bookworm` builder compiles wheels (`mysqlclient`) | Slim image without a toolchain, non-root user `app` (uid 1000), `collectstatic` at build time, gunicorn with 3 workers on `:8000`, health check on `/api/health/` |
| Frontend | `node:24-alpine` runs `npm ci` and `npm run build` | `nginx:1.27-alpine`: SPA fallback, `/assets/` cached for 1 year (hashed names), `index.html` not cached, proxy for `/api`, `/admin` and `/static`, 10 MB body limit |

## Dependabot

`.github/dependabot.yml` checks weekly for pip (`/backend`), npm (`/frontend`), Docker base images and GitHub Actions.

- Updates are **grouped**: one pull request for version updates and one for security updates per ecosystem.
- **Major versions are ignored** (Django 5+, React 19, Vite 6+…). They break compatibility and are done by hand in a dedicated pull request.
- The Python base image only receives patch updates, because Django 4.2 supports Python up to 3.12. Moving Python goes together with moving Django.

Every Dependabot pull request runs the full pipeline above before it is merged.
