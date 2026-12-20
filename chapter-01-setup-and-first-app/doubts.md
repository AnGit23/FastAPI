# Chapter 01 — Doubts: Setup & First App

> Questions that came up during setup. Full context: [../../notes.md](../../notes.md)

---

## Why `python3` and not `python` on macOS?

macOS ships without registering `python` as a command (Python 2 is gone). `python3` is always the safe command. On Windows the Python installer registers both.

**Rule:** on macOS always use `python3`, `pip3`, `uvicorn`. Never assume `python` works.

---

## Is Uvicorn part of Starlette?

**No.** They are separate packages with different roles:

| | Starlette | Uvicorn |
|---|---|---|
| Type | Python web framework | ASGI server binary |
| Does | Routing, middleware, HTTP objects | TCP connections, HTTP parsing |
| Analogy | The restaurant + kitchen | The building the restaurant is in |
| Install | Auto-installed with `pip install fastapi` | Separate: `pip install uvicorn` |

You could use Starlette with Uvicorn without FastAPI. FastAPI wraps Starlette and adds Pydantic + Swagger.

---

## Why create the venv inside `fastapi-demo/` and not `frontend/`?

`frontend/` is a React (Node.js) app — its packages live in `node_modules/`. The venv is for Python packages only. Putting venv inside `frontend/` would mix Python packages with JavaScript, break activation paths, and confuse `uvicorn main:app`.

```
fastapi-demo/
├── myEnv/          ← Python venv here
├── main.py
└── frontend/
    └── node_modules/   ← Node packages here (separate)
```

---

## Why `uv pip install` and not `uv install`?

`uv install` is not a valid command. `uv` has two interfaces:

| Command | Style | Requires |
|---|---|---|
| `uv pip install fastapi` | pip-compatible (no pyproject.toml needed) | Activated venv |
| `uv add fastapi` | Project management (like Poetry) | `pyproject.toml` must exist |

For this tutorial (plain venv, no `pyproject.toml`): always use `uv pip install`. Uv is 10–100x faster than pip because it's written in Rust — but syntax is identical.

---

## Why does `npm install` hang on a corporate SAP machine?

SAP laptops configure npm to use `https://npm.sap.com` (the internal SAP registry). That registry does not carry public packages like `react-scripts`.

Fix:
```bash
npm install --registry https://registry.npmjs.org
```

This overrides the registry for one install only — does not change global npm config.

---

## What does `uvicorn main:app --reload` mean and why is each part needed?

This is the command that starts your FastAPI development server. Each word has a specific job:

```
uvicorn      main      :      app         --reload
   │           │              │               │
   │      Python file     FastAPI()       dev-only
   │      (main.py,       instance        flag: watch
   │      no .py)         name            files, restart
   │                                      on change
   │
ASGI server
(installed separately:
 pip install uvicorn)
```

**Breaking it down:**

| Part | Meaning | What happens if wrong |
|---|---|---|
| `uvicorn` | Run the Uvicorn ASGI server | `command not found` — not installed or venv not active |
| `main` | Load Python module `main.py` | `ModuleNotFoundError` if file doesn't exist |
| `:app` | Use the object named `app` inside `main.py` | `"Import string must be in format module:attribute"` |
| `--reload` | Watch source files, restart on save | Server runs but you must `Ctrl+C` + restart after every code change |

**What `--reload` does exactly:**

1. Uvicorn starts and loads your app
2. It spawns a background file-watcher (using the `watchfiles` library)
3. When you save `main.py`, `models.py`, or any `.py` file, the watcher detects the change
4. Uvicorn gracefully shuts down the app and relaunches it — you see `Reloading...` in the terminal
5. Your browser hitting `localhost:8000` now gets the updated code

**Without `--reload`** (a common beginner mistake):
```
1. You add a new route: @app.get("/hello")
2. You save main.py
3. You hit localhost:8000/hello in the browser
4. 404 Not Found — the server is still running your OLD code
5. You have to Ctrl+C and re-run uvicorn manually
```

**`--reload` is for development only.** Never use it in production:
- File watching adds CPU overhead
- Auto-restart can interrupt in-flight requests
- In production, use a process manager (Gunicorn, Cloud Foundry, BTP) that handles restarts safely

**Our SAP agent on BTP** does not use `--reload`. BTP Cloud Foundry starts the app with:
```
gunicorn main:app --worker-class uvicorn.workers.UvicornWorker
```

---

## What is the error "Import string must be in format module:attribute"?

You ran `uvicorn main` instead of `uvicorn main:app`.

- `main` = the Python file
- `app` = the name of the `FastAPI()` instance inside `main.py`

Uvicorn found the file but didn't know which object inside it was the ASGI app. Fix: `uvicorn main:app --reload`.

---

## How do I know if an install affects globally, the venv, or just this folder?

**Check your terminal prompt:**
```
$                  ← no venv active → installs go user-wide
(myEnv) $          ← venv active → installs go into myEnv/ only
```

**Scope table:**

| Action | Scope | Stored at |
|---|---|---|
| `pip install X` (venv active) | Venv only | `myEnv/lib/python3.x/site-packages/` |
| `pip install X` (no venv) | User-wide | `~/.local/lib/python3.x/` |
| `sudo pip install X` | System-wide | `/usr/lib/python3/` |
| `npm install X` | Folder only | `./node_modules/` |
| `npm install -g X` | User-wide | `~/.local/lib/node_modules/` |
| VS Code interpreter | Folder only | `.vscode/settings.json` |

---

## Pylance shows "Import 'fastapi' could not be resolved"

This is a VS Code configuration issue, not a real Python error. FastAPI is installed correctly in `myEnv`; Pylance doesn't know which Python to use.

Fix:
```json
// .vscode/settings.json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/fastapi-demo/myEnv/bin/python3"
}
```

Then: `Cmd+Shift+P` → `Python: Select Interpreter` → pick `myEnv` → `Developer: Reload Window`.

Does NOT affect other VS Code windows (Joule, agent projects) — the setting is workspace-specific.
