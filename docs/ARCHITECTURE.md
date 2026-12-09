# Architecture

## Overview

```
┌──────────────────────┐   REST/JSON + JWT   ┌────────────────────────┐        ┌─────────┐
│ React SPA            │ ──────────────────▶ │ Django REST API        │ ─────▶ │ MySQL 8 │
│ Vite · Tailwind      │                     │ DRF · SimpleJWT        │        └─────────┘
│ Recharts · Axios     │ ◀────────────────── │ django-filter · OpenAPI│
└──────────────────────┘                     └────────────────────────┘
```

In Docker, nginx serves the built SPA and proxies `/api`, `/admin` and `/static` to gunicorn, so the browser sees a single origin. In development, the Vite dev server (`5174`) calls the backend (`8000`) directly, and the backend allows that origin through CORS.

## Repository layout

```
finance_tracker/
├── backend/                  Django project
│   ├── config/               settings, root URLs, pagination, health check, WSGI
│   ├── apps/                 one Django app per domain (see below)
│   ├── Dockerfile            multi-stage: build wheels → slim runtime (gunicorn)
│   ├── entrypoint.sh         runs migrations on start (DJANGO_MIGRATE=1)
│   └── requirements.txt
├── frontend/                 React SPA
│   ├── src/                  pages, components, services, hooks, context, utils
│   ├── Dockerfile            multi-stage: Vite build → nginx
│   └── nginx.conf.template   SPA fallback + reverse proxy to the backend
├── docs/                     this documentation
├── tests/                    Windows-only launcher integration scripts
├── .github/                  CI/CD workflow and Dependabot config
├── docker-compose.yml        db + backend + frontend
├── iniciar.vbs               Windows launcher (double-click)
├── ledger_proc.py            launcher process manager (Job Objects)
└── splash.html               splash screen shown while the launcher starts
```

## Backend

### Apps

| App | Responsibility | Main models |
|---|---|---|
| `users` | Custom user (email login), registration, profile, password change, logout, launcher shutdown | `User` |
| `accounts` | Where money lives, transfers between accounts, shared currency helpers | `Account`, `Transfer` |
| `incomes` | Income records | `Income` |
| `expenses` | Expense records and the category vocabulary | `Expense`, `ExpenseCategory` |
| `investments` | Investment records (cost basis) | `Investment`, `InvestmentType` |
| `goals` | Savings or spending goals and their contributions | `Goal`, `GoalContribution` |
| `planning` | Budget plan, plan items, upcoming and emergency expenses | `BudgetPlan`, `BudgetItem`, `PlannedExpense` |
| `dashboard` | Read-only aggregations for charts and summary cards | none |

### Layering

Each app follows the same split:

| File | Role |
|---|---|
| `models.py` | Data shape, constraints and indexes. No business logic. |
| `serializers.py` | Input validation and output representation |
| `filters.py` | `django-filter` FilterSets (date ranges, text search, choices) |
| `views.py` | HTTP only: permissions, scoping the queryset to the user, calling serializers or services |
| `services.py` | Business logic that spans models or needs a transaction, plus aggregation queries |
| `urls.py` | DRF router or explicit paths |

Services in the codebase:

- `accounts/services.py`: account balances and net worth.
- `accounts/currency.py`: `to_hnl`, `sum_hnl`, `sum_by_currency` and an ORM expression that converts a row to lempiras.
- `accounts/fields.py`: `MoneyRecordSerializerMixin`, the currency, exchange-rate and account rules shared by every money record.
- `goals/services.py`: `GoalContributionService.contribute`, which runs atomically.
- `planning/periods.py`: period arithmetic (biweekly, monthly, weekly, every N days).
- `planning/services.py`: the budget summary engine, plus paying and reopening planned expenses atomically.
- `dashboard/services.py`: every dashboard and statistics query.

### Request flow

```
HTTP request
  → config/urls.py → apps/<app>/urls.py
  → View / ViewSet           JWTAuthentication + IsAuthenticated (global defaults)
      get_queryset()         .filter(user=request.user)   ← data isolation
  → Serializer               validation, currency rules
  → Service (when needed)    transaction.atomic, aggregations
  → Model → MySQL
```

Global DRF defaults (`config/settings.py`):

- Authentication: `JWTAuthentication`. Permission: `IsAuthenticated`. Only register, login, token refresh, the health check and the schema/docs views are public.
- Filter backends: `DjangoFilterBackend`, `OrderingFilter`, `SearchFilter`.
- Pagination: `StandardResultsPagination` with 20 items per page, adjustable with `?page_size=` up to 100.
- Schema: `drf-spectacular` (OpenAPI 3).

### Data model

```
User ─┬─< Account ─┬─< Income
      │            ├─< Expense ──── 0..1 PlannedExpense (paid_expense)
      │            ├─< Investment
      │            └─< Transfer (from_account / to_account)
      ├─< Income / Expense / Investment   (account is optional)
      ├─< Goal ──< GoalContribution
      ├── BudgetPlan                       (one per user, created on first access)
      ├─< BudgetItem
      └─< PlannedExpense
```

Key points:

- Every record has a `user` foreign key with `on_delete=CASCADE`. Deleting a user deletes their data.
- `Income`, `Expense`, `Investment` and `PlannedExpense` store `amount`, `currency` (`HNL` or `USD`) and `exchange_rate` (lempiras per dollar at the time of the record). See [CURRENCY_AND_ACCOUNTS.md](CURRENCY_AND_ACCOUNTS.md).
- Records point to `Account` with `on_delete=PROTECT`, so an account with movements cannot be deleted. Archive it instead.
- All money fields are `DecimalField(max_digits=14, decimal_places=2)`. Exchange rates use 4 decimal places.
- Composite indexes on `(user, date)`, plus `(user, category)` and `(user, investment_type)`, support the dashboard queries.
- Table names are explicit (`users`, `accounts`, `transfers`, `incomes`, `expenses`, `investments`, `budget_plans`, `budget_items`, `planned_expenses`). Goals use Django's default names (`goals_goal`, `goals_goalcontribution`).

### Configuration

- Settings are read from environment variables with `django-environ` (`backend/.env` locally, container environment in Docker).
- Static files (admin, DRF, Swagger) are collected at image build time and served by WhiteNoise.
- `GET /api/health/` is a plain Django view with no authentication. It returns `200 {"status": "ok"}` when the database accepts connections and `503` when it does not. Docker and CI use it.

## Frontend

```
frontend/src/
├── main.jsx                  BrowserRouter + App
├── App.jsx                   routes; SingleTabGuard → AuthProvider → AppLayout
├── context/AuthContext.jsx   user state, login / logout / refreshUser
├── services/                 one module per API area (Axios)
│   └── api.js                Axios instance: base URL, Bearer token, 401 → refresh → retry
├── hooks/                    useApi (generic fetch), useAccounts
├── utils/                    format.js (currency L / $, dates, %), dates.js
├── components/
│   ├── layout/               AppLayout (protected routes), Sidebar, PageHeader
│   ├── ui/                   Button, Input, Modal, StatCard, Badge, MoneyFields,
│   │                         DateRangeFilter, EmptyState, Spinner, SingleTabGuard
│   └── charts/               ExpensePieChart, MonthlyBarChart, InvestmentDonut (Recharts)
└── pages/                    one page per route
```

| Route | Page | Purpose |
|---|---|---|
| `/login`, `/register` | `LoginPage`, `RegisterPage` | Public |
| `/dashboard` | `DashboardPage` | Summary cards, charts and accounts for a date range |
| `/plan` | `PlanPage` | Budget plan for the current or any other period |
| `/accounts` | `AccountsPage` | Accounts, balances, transfers, exchange rate |
| `/incomes` | `IncomesPage` | Income CRUD |
| `/expenses` | `ExpensesPage` | Expense CRUD |
| `/upcoming` | `UpcomingPage` | Upcoming and emergency expenses: pay, reopen, cancel |
| `/goals` | `GoalsPage` | Goals and contributions |
| `/investments` | `InvestmentsPage` | Investment CRUD |

Notes:

- **Tokens** are stored in `localStorage` (`access_token`, `refresh_token`). See [AUTHENTICATION.md](AUTHENTICATION.md).
- **`SingleTabGuard`** uses a `BroadcastChannel` so the app runs in only one browser tab at a time. A second tab is blocked.
- **Design system:** a dark "obsidian" palette with emerald (income), rose (expenses), sky (investments) and amber (warnings). Fonts are DM Sans (UI), DM Serif Display (headings) and JetBrains Mono (amounts). Tokens live in `tailwind.config.js`.
- **The UI is in Spanish.** Amounts are formatted as `L 1,234.50` or `$1,234.50` (`utils/format.js`).
