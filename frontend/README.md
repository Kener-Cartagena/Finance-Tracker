# Ledger — Frontend

React 18 single-page application for the Ledger finance tracker, built with Vite, Tailwind CSS, Recharts and Axios. The UI is in Spanish.

## Quick start

```bash
npm install
npm run dev        # → http://localhost:5174 (backend expected at http://localhost:8000)
npm run build      # production build in dist/
```

| Script | Port | Used by |
|---|---|---|
| `npm run dev` | 5174 | Local development |
| `npm run ledger` | 3001 | The Windows launcher (`iniciar.vbs`), which talks to the backend on 8472 |

`VITE_API_URL` (in `.env`) is the API base URL. Leave it empty to call `/api` on the same origin, which is what the Docker image does behind nginx.

## Structure

```
src/
  App.jsx          routes (SingleTabGuard → AuthProvider → protected AppLayout)
  context/         AuthContext: user state, login / logout
  services/        one Axios module per API area; api.js adds the JWT and refreshes it on 401
  hooks/           useApi, useAccounts
  utils/           currency (L / $), date and percent formatting
  components/      layout/ (sidebar, page header), ui/ (primitives), charts/ (Recharts)
  pages/           Dashboard, Plan, Accounts, Incomes, Expenses, Upcoming, Goals, Investments, Login, Register
```

## Design system

Dark "obsidian" theme with emerald (income), rose (expenses), sky (investments) and amber (warnings). Fonts: DM Sans (UI), DM Serif Display (headings), JetBrains Mono (amounts). Tokens live in `tailwind.config.js`.

## Documentation

- [Setup](../docs/SETUP.md)
- [Architecture: frontend section](../docs/ARCHITECTURE.md#frontend)
- [Authentication: token handling](../docs/AUTHENTICATION.md#frontend-handling)
- [API reference](../docs/API.md)
