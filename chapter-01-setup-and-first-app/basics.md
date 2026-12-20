# Chapter 01 — Setup & First FastAPI App

> From zero to a running server with one endpoint.
> Interactive diagram: [diagrams/localhost-vs-cloud.html](diagrams/localhost-vs-cloud.html)

---

## Setup steps (one-time)

```bash
# 1. Create project folder
mkdir fastapi-demo && cd fastapi-demo

# 2. Create virtual environment  (run from fastapi-demo/)
python3 -m venv myEnv

# 3. Activate venv
source myEnv/bin/activate          # macOS / zsh
# myEnv\Scripts\Activate.ps1      # Windows PowerShell

# 4. Install FastAPI + uvicorn  (run from fastapi-demo/, with venv active)
pip install fastapi uvicorn
# or faster: uv pip install fastapi uvicorn
```

**What "activate" does:** changes `PATH` so `python` / `pip` point to `myEnv/bin/python` instead of the system Python. All installs go into the venv only.

---

## First endpoint

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def greet():
    return "Welcome to the SAP FI Agent API"
```

```bash
# Start the server  (from fastapi-demo/, with venv active)
uvicorn main:app --reload

# → Uvicorn running on http://127.0.0.1:8000
# → Application startup complete
```

**`main:app` breakdown:**
- `main` = the Python file (`main.py`)
- `app` = the name of the `FastAPI()` object inside it

`--reload` = auto-restart on file save. Development only — adds overhead.

---

## Stack layers

```
You type: uvicorn main:app
                 ↓
         ┌─────────────┐
         │  Uvicorn    │  ← ASGI server: TCP, HTTP parsing, TLS
         └──────┬──────┘
                │ ASGI protocol
         ┌──────▼──────┐
         │  Starlette  │  ← web framework: routing, middleware, request/response objects
         └──────┬──────┘
                │ wraps
         ┌──────▼──────┐
         │  FastAPI    │  ← adds Pydantic, Swagger, Depends() on top of Starlette
         └──────┬──────┘
                │
         Your route handler
```

**Uvicorn ≠ Starlette.** They are separate packages. Uvicorn is the server runtime; Starlette is the web framework FastAPI builds on. `pip install fastapi` installs Starlette automatically; Uvicorn is a separate install.

---

## Localhost vs port

| Concept | Value | Meaning |
|---|---|---|
| Localhost | `127.0.0.1` | "this machine only" — not accessible from outside |
| Port | `8000` | uvicorn's default door number |
| Full address | `http://127.0.0.1:8000` | printed in terminal at startup |

**Two programs cannot share a port.** React uses `3000`; FastAPI uses `8000` — they coexist.

If you get `[Errno 48] Address already in use`:
```bash
lsof -i :8000       # find what process owns port 8000
kill <PID>          # stop it
# or
pkill -f uvicorn    # kill all uvicorn processes
```

---

## Daily workflow (every new terminal)

| Step | Command | Frequency |
|---|---|---|
| 1. Activate venv | `source myEnv/bin/activate` | Every new terminal |
| 2. Start server | `uvicorn main:app --reload` | Every time you work |
| Install packages | `pip install X` or `uv pip install X` | Only when adding new libs |
| Create venv | `python3 -m venv myEnv` | Once per project |

**Prompt check:** `(myEnv) $` prefix = venv active. No prefix = installs go user-wide, not into the venv.

---

## Installed package scope

| Install command | Where packages land | Affects |
|---|---|---|
| `pip install X` (venv active) | `myEnv/lib/python3.x/site-packages/` | This project only |
| `pip install X` (no venv) | `~/.local/lib/python3.x/` | All your Python projects |
| `sudo pip install X` | `/usr/lib/python3/` | All users on the machine |
| `npm install X` | `./node_modules/` | Current folder only |
| `npm install -g X` | `~/.local/lib/node_modules/` | All Node projects |
