# Chapter 05 — Basics: Advanced FastAPI

> Covers async, middleware, dependency injection, background tasks, lifespan, APIRouter, and auth patterns.
> Doubts: [doubts.md](doubts.md) | Interview questions: [interview-questions.md](interview-questions.md)

---

## async def vs def — which to use?

```python
# Use async def when calling any I/O (network, DB, file)
@app.get("/documents")
async def get_documents():
    result = await db.execute(query)   # non-blocking DB call
    return result

# Use def for CPU-only work (calculations, transformations)
@app.get("/calculate")
def compute_tax(amount: float):
    return {"tax": amount * 0.19}
```

**Rule:**
- If your function uses `await` anywhere → must be `async def`
- If your function only does CPU work → `def` (runs in thread pool, doesn't block event loop)
- If unsure → `async def` is safe for both

---

## Dependency Injection with `Depends`

`Depends` lets you inject shared resources (DB connections, auth checks, config) into route handlers without repeating setup code.

```python
from fastapi import Depends
from sqlalchemy.orm import Session
from database import SessionLocal

def get_db():
    db = SessionLocal()
    try:
        yield db          # provide to route
    finally:
        db.close()        # always clean up, even on error

@app.get("/products")
def get_all(db: Session = Depends(get_db)):
    return db.query(Product).all()
```

FastAPI calls `get_db()`, provides the yielded value, and runs cleanup after the route returns.

---

## Background Tasks

Run work after the response is sent — useful for logging, notifications, audit trails:

```python
from fastapi import BackgroundTasks

def write_audit_log(action: str, user: str):
    # runs after response — user does not wait
    with open("audit.log", "a") as f:
        f.write(f"{action} by {user}\n")

@app.post("/documents")
def create_document(
    doc: Document,
    background_tasks: BackgroundTasks
):
    # save to DB first
    save_to_db(doc)
    # schedule audit log — does not delay response
    background_tasks.add_task(write_audit_log, "create", "user1")
    return {"status": "created"}
```

**NOT for LLM inference** — LLM calls are part of the response (the user wants the answer). Background tasks are for fire-and-forget side effects.

---

## APIRouter — organizing routes into modules

For larger apps, split routes into separate files:

```python
# routers/products.py
from fastapi import APIRouter

router = APIRouter(prefix="/products", tags=["products"])

@router.get("/")
def get_all(): ...

@router.post("/", status_code=201)
def create(): ...

# main.py
from fastapi import FastAPI
from routers import products

app = FastAPI()
app.include_router(products.router)
```

Same as Flask Blueprints. Routes still appear in Swagger UI; `tags=["products"]` groups them.

---

## Application Lifespan — startup/shutdown

For resources that live for the whole app lifetime (DB connection pools, ML model loading):

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # STARTUP — runs before first request
    print("Loading ML model...")
    app.state.model = load_model()
    yield
    # SHUTDOWN — runs after last request
    print("Cleaning up...")
    app.state.model = None

app = FastAPI(lifespan=lifespan)
```

The old `@app.on_event("startup")` decorator is deprecated; use `lifespan` instead.

---

## CORSMiddleware — browser-only

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Only needed if a browser is making requests.** The browser's same-origin policy blocks cross-origin requests unless the server explicitly allows them via CORS headers.

Server-to-server calls (our SAP Joule → agent) have no browser, so no CORS is needed.

---

## OAuth2 + JWT — standard FastAPI auth pattern

FastAPI provides `OAuth2PasswordBearer` as a utility for extracting tokens from Authorization headers. The tutorial pattern:

```python
from fastapi.security import OAuth2PasswordBearer
from fastapi import Depends, HTTPException

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/me")
def get_me(token: str = Depends(oauth2_scheme)):
    # decode and validate JWT here
    user = decode_jwt(token)
    if not user:
        raise HTTPException(status_code=401)
    return user
```

**Our SAP agent does NOT use this.** The A2A framework validates SAP IAS JWT before our code runs. We never see raw tokens.

---

## Stack layers recap

```
HTTP request
    │
    ▼
Uvicorn         ← ASGI server: TCP + HTTP parsing
    │
    ▼
Middleware       ← runs for every request (CORS, logging, timing)
    │
    ▼
FastAPI router  ← matches path + method → picks route handler
    │
    ▼
Depends()       ← resolves dependencies (DB, auth, config)
    │
    ▼
Route handler   ← your code: Pydantic validated, clean Python objects
    │
    ▼
BackgroundTasks ← runs after response is sent
```
