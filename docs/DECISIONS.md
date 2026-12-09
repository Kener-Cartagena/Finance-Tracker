# Design decisions

## `DecimalField` for all money

Floating point cannot represent most decimal fractions exactly (`0.1 + 0.2 = 0.30000000000000004`). Every amount is a `DecimalField` with 2 decimal places, and every exchange rate has 4. Conversions use `Decimal` and round half-up to cents.

## Each record stores its own exchange rate

Recalculating history with today's rate would make past months change every time the rate moves. Each income, expense, investment and planned expense saves the rate in effect when it was recorded, so reported totals stay stable. Balances and pending commitments use the current rate because they describe money as it is worth today. See [CURRENCY_AND_ACCOUNTS.md](CURRENCY_AND_ACCOUNTS.md).

## Totals in lempiras, records in their native currency

The user earns and spends in both HNL and USD. Storing the native amount keeps the record faithful ("I paid $20"). Converting only for totals keeps every chart in one comparable unit. The `*_by_currency` fields keep the native breakdown available.

## Account currency wins

When a record is linked to an account, its currency is forced to the account's. A dollar expense cannot be booked against a lempira account by mistake, so balances stay consistent. An account's currency is locked once it has movements.

## `PROTECT` on accounts, archive instead of delete

Deleting an account with movements would leave records pointing nowhere or silently remove history. Foreign keys use `on_delete=PROTECT`, and the API suggests archiving, which hides the account but keeps its records.

## Data isolation in `get_queryset()`

Every ViewSet filters by `request.user`, and every create injects `user=request.user`. Another user's ids return `404`, not `403`, so their existence is not revealed. Serializer fields that reference accounts use a queryset restricted to the user's own accounts.

## Thin views, logic in services

Views handle HTTP. Anything that spans several models or must be atomic lives in a service: goal contributions, paying and reopening planned expenses, the budget engine, dashboard aggregations. This keeps one place per rule and makes the logic testable without HTTP.

## Atomic multi-write operations

- A goal contribution creates the contribution, updates the goal and (for `expense` goals) creates an expense.
- Paying a planned expense creates the expense and links it.
- Reopening deletes the expense and resets the status.

Each runs inside `transaction.atomic`: either everything is saved or nothing is.

## Aggregations in the database

Totals use `Sum` over a `CASE` expression (`amount × exchange_rate` for USD rows) instead of looping in Python. This scales with the number of records, and composite indexes on `(user, date)`, `(user, category)` and `(user, investment_type)` support the filters.

## The plan commits the larger of budgeted and spent

For fixed items with a category, the plan reserves `max(budgeted, spent)`. Underspending does not make money "free" before the period ends, and overspending reduces the free-spending amount right away. Investments follow the same rule. Overdue upcoming expenses are reserved in the current period so they are never forgotten.

## Email login and JWT with rotation and blacklist

Email is easier to remember than a username. JWT keeps the API stateless for the SPA. Refresh tokens rotate and the old ones are blacklisted, so logout really revokes the session and a leaked refresh token has a short useful life.

## Same-origin deployment behind nginx

In Docker, nginx serves the SPA and proxies `/api`, `/admin` and `/static`. The browser sees one origin, so there is no CORS in production and the admin's CSRF check only needs `CSRF_TRUSTED_ORIGINS`.

## Separate port ranges per environment

Development (8000/5174), the Windows launcher (8472/3001) and Docker (8080) never overlap, so they can run at the same time, and the launcher can reliably tell its own processes from others.

## Job Objects for the Windows launcher

Stopping by process name or PID can kill unrelated programs, for example another Django or Node server. A named Job Object contains every child process, verifies identity before terminating, and stops the whole tree at once. See [DESKTOP_LAUNCHER.md](DESKTOP_LAUNCHER.md).

## Major dependency upgrades are manual

Dependabot groups minor and patch updates and ignores major versions. Upgrades such as Django 5 or React 19 need code changes and are done deliberately in their own pull request, with the full CI pipeline as a safety net.
