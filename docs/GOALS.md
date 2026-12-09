# Goals

A goal is an amount you want to reach, for example "Fondo de emergencia — L 20,000 — by 2027-06-30". You move it forward with contributions.

Code: `backend/apps/goals/`. UI: `/goals`.

## Model

| Field | Notes |
|---|---|
| `name`, `target_amount`, `deadline` (optional) | Set by the user |
| `category` | `investment` (default) or `expense` (see below) |
| `current_amount` | Read-only. Increased only by contributions. |
| `is_completed` | Read-only. Set when `current_amount` reaches `target_amount`. |
| `progress_percentage` | `current_amount / target_amount × 100`, rounded to 2 decimals |

`GoalContribution` stores each `amount`, `date` and optional `note`.

## Contributing

`POST /api/goals/{id}/contribute/` with `{amount, date, note?}` runs `GoalContributionService.contribute` inside one database transaction:

1. Create the `GoalContribution`.
2. Add the amount to `current_amount`. If that reaches the target, set `is_completed = true` and **cap `current_amount` at `target_amount`**.
3. If the goal's category is **`expense`**, also create an `Expense` (category `other`, description `Goal: <name>`, the user's current exchange rate). The contribution then lowers the net balance on the dashboard.

If any step fails, nothing is saved. The response is `200 {"goal": {…}, "contribution": {…}}`.

| Category | Effect on the balance |
|---|---|
| `investment` | None. The goal only tracks progress toward money you are setting aside. |
| `expense` | The contribution is also recorded as a spent expense |

`GET /api/goals/{id}/contributions/` lists a goal's contributions, newest first. `GET /api/dashboard/goals/` returns a compact progress list (including `remaining_amount`) for the dashboard.

## Limitations

- Goal amounts have no currency field. The UI treats them as lempiras.
- The expense created for an `expense` goal is not linked to an account and stays when the goal is deleted.
- Contributions cannot be edited or deleted through the API.
