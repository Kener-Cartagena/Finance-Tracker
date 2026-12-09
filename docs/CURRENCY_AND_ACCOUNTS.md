# Currency and accounts

Ledger handles two currencies, **lempiras (HNL)** and **US dollars (USD)**. Every total the app reports is in lempiras.

## Exchange rate

- `User.exchange_rate` holds the user's current rate, in **lempiras per dollar** (default `26`). It is edited on the Accounts page (`PATCH /api/auth/me/`) and must be greater than 0.
- Every money record (`Income`, `Expense`, `Investment`, `PlannedExpense`) stores its own `currency` and `exchange_rate`. When a record is created without a rate, it takes the user's current rate.

### Which rate is used where

| Figure | Rate used |
|---|---|
| Totals of incomes, expenses and investments (dashboard, plan, `amount_hnl`) | The rate **stored on each record** |
| Account balances in HNL (`balance_hnl`, `accounts_total_hnl`) | The user's **current** rate |
| Pending upcoming expenses, plan items and expected income in USD | The user's **current** rate (they have not happened yet) |

Because recorded transactions keep their own rate, updating today's rate does not rewrite past months. Balances and future commitments, on the other hand, reflect what the money is worth now.

### Helpers (`backend/apps/accounts/currency.py`)

| Function | Purpose |
|---|---|
| `to_hnl(amount, currency, rate)` | Convert one amount, rounded half-up to cents |
| `hnl_expression(field)` | ORM expression `amount × exchange_rate` for USD rows, `amount` for HNL rows |
| `sum_hnl(queryset)` | Database-side total in lempiras |
| `sum_by_currency(queryset)` | Native totals, e.g. `{"HNL": 1200, "USD": 500}` |

## Accounts

An account is a place where money lives, for example "Banco Atlántida", "Airtm" or "Efectivo". Users create their own. Nothing is predefined.

| Field | Notes |
|---|---|
| `name` | Unique per user, case-insensitive |
| `kind` | `bank` (Banco), `wallet` (Billetera digital), `cash` (Efectivo), `other` (Otro) |
| `currency` | `HNL` or `USD`. Cannot change once the account has movements, because that would reinterpret its history. |
| `initial_balance` | Money already in the account before tracking started |
| `is_archived` | Hides the account from net worth and from the dashboard list |

### Balance

```
balance = initial_balance
        + incomes − expenses − investments        (records linked to the account)
        + transfers in (amount_received) − transfers out (amount)
```

The balance is computed in the account's own currency (`accounts/services.py::account_balances`) and then valued in lempiras at the current rate. Net worth (`GET /api/accounts/balances/`) is the sum of the non-archived accounts.

Records without an account still count in income, expense and investment totals, but they do not move any account balance.

### Linking records to an account

- When a record has an `account`, its `currency` is **forced to the account's currency**.
- The account must belong to the same user. Otherwise the request fails validation.
- Records reference accounts with `on_delete=PROTECT`. Deleting an account with movements returns `400` and asks you to archive it instead.

## Transfers

A transfer moves money between two of the user's accounts.

| Case | Rule |
|---|---|
| Same currency | `amount_received` defaults to `amount` and must equal it |
| Different currencies (a conversion) | `amount_received` is required: how much actually arrived |

Example: send $200 from Airtm (USD) and receive L 5,200 in Banco Atlántida (HNL). The response includes `effective_rate = amount_received / amount = 26.0000`.

The source and destination accounts must differ, and amounts must be greater than 0.
