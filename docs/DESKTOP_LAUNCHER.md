# Windows launcher (Ledger)

For daily use on Windows, the app starts with a double-click instead of two terminals. The launcher runs its **own** backend and frontend on dedicated ports and stops exactly those processes, never anything else on the machine.

| Piece | Role |
|---|---|
| `iniciar.vbs` | Entry point (double-click). Shows the splash screen, starts the servers through `ledger_proc.py start` and opens the browser. |
| `splash.html` | Borderless HTA splash screen (`mshta.exe`) with the logo and a loading bar |
| `ledger_proc.py` | Process manager built on Windows **Job Objects**, using only the standard library and `ctypes`. Subcommands: `start`, `stop`, `status`. |
| `POST /api/auth/shutdown/` | Used by the **"Apagar Sistema y Salir"** button in the sidebar. Delegates to `ledger_proc.py stop`. |
| `.ledger/` | Runtime state, git-ignored: `ledger.log`, `backend.log`, `frontend.log`, `run.json`, `status.txt` |

## Requirements

- Windows 10 or later.
- Backend virtualenv at `backend\venv`, with dependencies installed and `backend/.env` configured ([SETUP.md](SETUP.md)).
- `npm install` already run in `frontend`.
- Ports **8472** (backend) and **3001** (frontend) free. They are separate from the development ports (8000/5174) and Docker (8080), so the three setups can run side by side.

## Start sequence

1. `iniciar.vbs` shows the splash screen and looks for Opera or Opera GX. Without one it uses the default browser.
2. It runs `backend\venv\Scripts\python.exe ledger_proc.py start` and waits.
3. `start`:
   - Takes a start lock, so two launchers cannot race.
   - If its own instance is already running and both ports belong to it, it reports `OK` and does nothing else. An incomplete instance is restarted after its identity is verified.
   - If a port is taken by **any other process**, it reports `CONFLICT` with the process name and PID. It never adopts or kills a foreign process.
   - Creates a Job Object with a random name (`Local\Ledger-<uuid>`) and launches, inside it:
     - `manage.py runserver 127.0.0.1:8472`
     - `npm run ledger` (Vite on `3001`, with `VITE_API_URL=http://127.0.0.1:8472`)
   - Sets `LEDGER_HOME` and `LEDGER_JOB_NAME` in the servers' environment.
   - Records the root processes' identity (PID, creation time, executable) in `.ledger/run.json`.
   - Waits up to 30 s until both ports are listening **and every listener belongs to the Job**.
   - Writes `OK`, `CONFLICT` or `ERROR` plus a message to `.ledger/status.txt`, then exits. No resident process stays behind: the Job lives as long as its processes do.
4. `iniciar.vbs` reads the status. On `OK` it closes the splash screen and opens `http://localhost:3001`. Otherwise it shows the message in a dialog.

## Shutdown

From the UI, **Apagar Sistema y Salir** calls `POST /api/auth/shutdown/`:

1. The request must be authenticated and come from a **loopback** address. Otherwise it returns `403`.
2. If the backend was not started by the launcher, because `LEDGER_HOME` or `LEDGER_JOB_NAME` is missing (for example the development server), it returns `409` and stops nothing.
3. It creates `.ledger/stop.pending` atomically, so concurrent requests answer "already in progress".
4. It starts `ledger_proc.py stop --job … --requester-pid … --request-id …` **outside the Job** (`CREATE_BREAKAWAY_FROM_JOB`), so the helper survives the termination.
5. The helper checks that the Job matches the registry, that the requesting backend belongs to the Job and that the root processes' identity matches. It then writes `accepted` and, after a short delay so the HTTP response reaches the browser, calls `TerminateJobObject`. That stops the backend, Vite and all their children together.
6. The endpoint answers `200` only after the helper has accepted (5 s timeout). A refusal returns `409`, and any other failure returns `500`.

From a terminal:

```bat
backend\venv\Scripts\python.exe ledger_proc.py status   & rem JSON diagnostics
backend\venv\Scripts\python.exe ledger_proc.py stop     & rem stop the registered instance
```

## Safety guarantees

- Nothing is ever killed by executable name or by a bare PID. Only the verified Job is terminated.
- A port held by a process outside the Ledger Job is reported as a conflict and left alone.
- The shutdown endpoint takes no input from the request body and only works on the machine itself.

## Troubleshooting

| Symptom | Check |
|---|---|
| Dialog shows a port conflict | Another program uses 8472 or 3001. The message names it. Close it or change the ports in `ledger_proc.py` and `iniciar.vbs` (`PUERTO_FRONT`). |
| "No se encontró …python.exe" | Create the virtualenv at `backend\venv` |
| Servers did not respond within 30 s | `.ledger\backend.log` and `.ledger\frontend.log` (database down, missing `npm install`, etc.) |
| Shutdown button answers 409 | The app was not started by `iniciar.vbs` (expected in development) |

## Tests

Windows-only scripts in `tests/`, run manually with the project virtualenv. They are not part of CI.

```bat
backend\venv\Scripts\python.exe tests\t0_job_prototype.py
backend\venv\Scripts\python.exe tests\ledger_isolation_test.py
```

- `t0_job_prototype.py` checks the Job Object mechanics: the Job outlives its launcher, children and grandchildren stay inside it, breakaway processes escape, and termination only affects the Job.
- `ledger_isolation_test.py` checks that start and stop never touch other servers on the development ports, Vexto POS (`--vexto-port`) or decoys. Set `LEDGER_TEST_EMAIL` and `LEDGER_TEST_PASSWORD` for an existing user to also test the HTTP shutdown endpoint.
