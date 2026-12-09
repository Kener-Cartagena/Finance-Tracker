# Budget planning

The plan answers one question for each pay period: *"This period I got X. I must pay Y, save Z and invest W. How much can I still spend freely, and how much per day?"*

Code: `backend/apps/planning/` (`models.py`, `periods.py`, `services.py`, `views.py`). UI: `/plan` and `/upcoming`.

## Plan settings (`BudgetPlan`)

There is one plan per user. It is created automatically on the first `GET /api/planning/plan/`.

| Field | Description |
|---|---|
| `period_type` | `biweekly` (default), `monthly`, `weekly`, `custom` |
| `custom_days` | Period length for `custom` (1–366, default 15) |
| `anchor_date` | Start date that `weekly` and `custom` count from. Set to today if missing. |
| `expected_income` | Optional. Used as the base until real income for the period is recorded. |
| `expected_income_currency` | `HNL` or `USD` (default `USD`) |

### Periods (`periods.py`)

| Type | How time is sliced | Example label |
|---|---|---|
| `biweekly` | Days 1–15 and 16 to the end of the month | `1–15 dic 2026` |
| `monthly` | Calendar month | `Diciembre 2026` |
| `weekly` | 7-day blocks from `anchor_date` | `30 nov – 6 dic 2026` |
| `custom` | N-day blocks from `anchor_date`, also backwards before it | `11–20 nov 2026` |

The summary for any date is `GET /api/planning/summary/?date=YYYY-MM-DD`. The response includes `prev_date` and `next_date`, which the UI uses to move between periods.

## Plan items (`BudgetItem`)

Lines that repeat in every period:

| `item_type` | Meaning | Example |
|---|---|---|
| `fixed` | Fixed expense. With a `category`, it is compared with real spending in that category. | Universidad L 2,400 (`university`) |
| `savings` | Money set aside | Reparaciones 10 % |
| `investment` | Money to invest | Invertir $50 |

- `amount_type`: `fixed` (an amount in `currency`) or `percent` (a percentage of the period's income, at most 100).
- Only `fixed` items can have a category. For other types it is cleared.
- `is_active` and `order` control which items count and the display order.

## How the summary is calculated

All figures are in lempiras.

1. **Income base**
   - `received`: real incomes dated inside the period.
   - `expected`: `expected_income` converted at the current rate.
   - `basis = max(received, expected)`. `basis_source` reports whether the base is `actual`, `expected` or `none`.

2. **Committed money**
   - **Fixed items.** For each category, the plan commits whichever is larger: what you budgeted or what you actually spent in that category. Overspending a fixed category eats into free spending. Fixed items without a category commit their planned amount.
   - **Savings items:** their planned amount.
   - **Investments:** `max(planned investment, actual investments in the period)`.
   - **Upcoming expenses still pending** with a due date inside the period are reserved. In the **current** period, overdue items are also reserved, so they are never lost.
   - **Upcoming expenses already paid** inside the period. Their generated expenses are kept out of variable spending.

3. **Free spending ("fun money")**

   ```
   available = basis − committed_total
   spent     = expenses in the period that are not in a fixed-item category
               and did not come from an upcoming expense
   remaining = available − spent
   per_day   = remaining / days left in the period   (0 if nothing remains)
   ```

The response also includes `items` (each line with `planned_hnl`, `spent_hnl` and `remaining_hnl`), `totals`, `upcoming` and `variable_by_category`.

```jsonc
{
  "period": { "type": "biweekly", "label": "1–15 dic 2026", "start": "2026-12-01", "end": "2026-12-15",
              "days": 15, "days_left": 8, "is_current": true,
              "prev_date": "2026-11-16", "next_date": "2026-12-16" },
  "exchange_rate": "26.0000",
  "income": { "received_hnl": "…", "expected_hnl": "…", "pending_hnl": "…",
              "basis_hnl": "…", "basis_source": "actual", "received_by_currency": { … } },
  "items": [ … ],
  "totals": { "fixed_planned": "…", "fixed_spent": "…", "fixed_committed": "…",
              "savings_planned": "…", "investment_planned": "…", "investment_actual": "…",
              "investment_committed": "…", "upcoming_reserved": "…", "planned_paid": "…",
              "committed_total": "…", "expenses_total": "…" },
  "upcoming": [ { "id": 3, "name": "Frenos del carro", "amount_hnl": "3500.00",
                  "due_date": "2026-12-10", "is_emergency": false, "is_overdue": false } ],
  "fun": { "available": "…", "spent": "…", "remaining": "…", "per_day": "…" },
  "variable_by_category": [ { "category": "food", "label": "Comida", "total": "…" } ]
}
```

## Upcoming and emergency expenses (`PlannedExpense`)

Expenses you know are coming, for example "Reparar frenos del carro — L 3,500 — due 2026-12-10".

| Field | Notes |
|---|---|
| `name`, `amount`, `currency`, `exchange_rate` | The rate defaults to the user's current rate |
| `due_date`, `is_emergency`, `category` (default `repairs`), `notes` | |
| `status` | `pending` → `paid` or `cancelled` (read-only, changed through the actions below) |
| `amount_hnl` | Valued at the **current** rate (what it will cost today) |
| `days_until_due` | Negative when overdue |
| `paid_expense`, `paid_date`, `paid_amount` | Set once paid |

Lifecycle:

```
pending ──pay──▶ paid ──reopen──▶ pending
   └────cancel──▶ cancelled                (a paid item must be reopened first)
```

- **`pay`** creates a real `Expense` with the planned category and name as its description, links it, and marks the item paid, all in one transaction. You can override `date`, `amount`, `account`, `currency` and `exchange_rate`. When the account's currency differs from the planned one, `amount` is required.
- **`reopen`** deletes the generated expense and sets the item back to `pending`, atomically.
- **`cancel`** marks it as no longer needed.

The dashboard overview also reports `pending_planned_hnl` and `pending_planned_count`.

## Tests

`backend/apps/planning/tests.py` covers biweekly, monthly and custom periods (including dates before the anchor), the full plan calculation, expected income used until income is received, paying and reopening, paying in another currency, and reserving overdue items only in the current period.
