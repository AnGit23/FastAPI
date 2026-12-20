# Chapter 05 — Interview Questions: Advanced FastAPI

> Q02, Q05, Q06, Q07, Q10, Q11, Q12, Q13, Q14, Q18, Q20 from the main list.

---

## Q02: What is the difference between `async def` and `def` in FastAPI?

**`async def` = non-blocking I/O via event loop. `def` = runs in thread pool.**

| | `async def` | `def` |
|---|---|---|
| Use when | Calling DB, external APIs, file I/O | CPU-only math, transformations |
| Requires | `await` on every I/O call | Nothing special |
| Concurrency | Event loop: one thread handles many | Thread pool: one thread per request |
| Our agent | All routes are `async def` | — |

SAP agent example:
```python
@app.post("/fi-check")
async def run_fi_check(request: FICheckRequest):
    result = await agent.invoke(...)   # awaits S4 OData + AI Core
    return result
```

> One-liner: `async def` with `await` lets one thread handle 100 concurrent I/O-bound requests. `def` blocks the thread.

---

## Q05: How would you handle a slow/long-running operation in FastAPI?

Options by use case:

| Scenario | Approach |
|---|---|
| I/O wait (DB, network) | `async def` + `await` — event loop handles others |
| Background side effect | `BackgroundTasks.add_task()` — returns response first |
| CPU-heavy work | Offload to `asyncio.run_in_executor()` or Celery |
| LLM streaming | `StreamingResponse` — sends tokens as they arrive |

Our agent uses streaming for LLM responses — the user sees tokens as they arrive, so a 30-second LLM call feels like a 1-second start:
```python
from fastapi.responses import StreamingResponse

async def stream_tokens():
    async for chunk in agent.stream(...):
        yield chunk

@app.post("/fi-check/stream")
async def stream_fi_check(request: FICheckRequest):
    return StreamingResponse(stream_tokens(), media_type="text/event-stream")
```

> One-liner: async for I/O wait, BackgroundTasks for fire-and-forget side effects, StreamingResponse for progressive results.

---

## Q06: How does authentication work in FastAPI?

**Standard pattern: OAuth2PasswordBearer (token extraction) + JWT decode + Depends.**

```python
from fastapi.security import OAuth2PasswordBearer
from fastapi import Depends

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

async def get_current_user(token: str = Depends(oauth2_scheme)):
    user = decode_jwt(token)
    if not user:
        raise HTTPException(status_code=401)
    return user

@app.get("/me")
async def get_me(user = Depends(get_current_user)):
    return user
```

**Our SAP agent auth is different:**
- SAP IAS JWT validated by A2A framework BEFORE our code runs
- BTP Destination proxy handles S4 credentials transparently
- AI Core uses service binding — no JWT needed in our code

> One-liner: FastAPI provides OAuth2PasswordBearer for token extraction + Depends for auth enforcement. Our SAP agent delegates auth entirely to the BTP platform layer.

---

## Q07: What is ASGI? Why does FastAPI use it?

**ASGI (Asynchronous Server Gateway Interface) is the Python standard for async web frameworks.**

ASGI enables:
- Thousands of concurrent connections on one thread (via event loop)
- WebSockets (long-lived connections)
- Server-Sent Events / streaming
- HTTP/2

WSGI (old standard) could only handle one request per thread synchronously.

FastAPI implements ASGI, Uvicorn is the ASGI server. The interface between them is defined by the ASGI spec — this is why you can run a FastAPI app on any ASGI-compatible server (Uvicorn, Hypercorn, Daphne).

> One-liner: ASGI is the async version of WSGI. FastAPI implements ASGI; Uvicorn is the server that runs it.

---

## Q10: How does FastAPI support building microservices?

**APIRouter separates concerns. Each service is independently deployable.**

```python
# routers/documents.py
router = APIRouter(prefix="/documents", tags=["documents"])

# routers/vendors.py
router = APIRouter(prefix="/vendors", tags=["vendors"])

# main.py
app.include_router(documents.router)
app.include_router(vendors.router)
```

Each router can become its own FastAPI service. Services communicate via HTTP (calling each other's endpoints) or message queues.

Our agent is itself a microservice: Joule calls `POST /fi-check`, we call S4 and AI Core, we respond.

> One-liner: APIRouter modularizes routes; each module can become an independent service. FastAPI makes inter-service HTTP calls natural with async httpx.

---

## Q11: What is dependency injection (DI) in FastAPI?

**`Depends` injects shared resources into routes without repeating setup code.**

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/products")
def get_all(db: Session = Depends(get_db)):
    return db.query(Product).all()
```

FastAPI resolves dependencies in a tree — dependencies can depend on other dependencies. `yield`-based dependencies get teardown after the response.

> One-liner: Depends = "give me this resource for the request's lifetime, then clean up." No global state, no copy-pasting connection logic.

---

## Q12: What is the application lifespan in FastAPI?

**Lifespan manages startup and shutdown logic for the whole app — not per-request.**

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # STARTUP
    app.state.db_pool = await create_db_pool()
    yield
    # SHUTDOWN
    await app.state.db_pool.close()

app = FastAPI(lifespan=lifespan)
```

Use for: loading ML models once at startup, creating DB connection pools, initializing SAP service bindings.

> One-liner: lifespan = `@asynccontextmanager` with `yield`. Code before yield runs at startup; code after yield runs at shutdown.

---

## Q13: What is APIRouter? How is it different from app routes?

**APIRouter groups related routes into a module. `app.include_router()` mounts them.**

Same as Flask Blueprints. No behavioral difference — routes registered via router appear in Swagger, handle requests, and validate Pydantic exactly the same as routes on `app`.

Benefits: smaller `main.py`, team members own separate files, `prefix` and `tags` applied once to all routes in the module.

> One-liner: APIRouter = blueprint for a logical group of routes. Mount it with `app.include_router(router)`.

---

## Q14: What are FastAPI BackgroundTasks?

**BackgroundTasks run a function AFTER the HTTP response is sent — fire-and-forget.**

```python
@app.post("/order")
def create_order(order: Order, bg: BackgroundTasks):
    save_order(order)
    bg.add_task(send_confirmation_email, order.email)
    return {"status": "created"}    # returns immediately
# send_confirmation_email runs after response is delivered
```

**Not for:** long-running work the user needs to wait for. For that use async streaming or a task queue (Celery, SAP BTP Job Scheduling).

> One-liner: BackgroundTasks = run after response. User gets an immediate answer; side effects happen afterward.

---

## Q18: How do you deploy FastAPI with Docker and Gunicorn?

```dockerfile
FROM python:3.11
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["gunicorn", "main:app", "--workers", "4", "--worker-class", "uvicorn.workers.UvicornWorker", "--bind", "0.0.0.0:8000"]
```

Gunicorn manages 4 worker processes; each worker runs Uvicorn. This gives:
- Multiple CPU cores (4 workers = 4 cores)
- Each worker handles async I/O via its own event loop

**BTP context:** Our SAP agent deploys as a Docker container on Cloud Foundry (BTP). The same pattern applies, but BTP's CF handles port binding and scaling.

> One-liner: Gunicorn = process manager. UvicornWorker = async runtime. 4 workers = 4 cores used in parallel.

---

## Q20: How do you handle errors and exceptions in FastAPI?

```python
from fastapi import HTTPException
from fastapi.responses import JSONResponse
from fastapi.requests import Request

# Simple: raise HTTPException
@app.get("/product/{id}")
def get_product(id: int):
    product = find_product(id)
    if not product:
        raise HTTPException(status_code=404, detail="Not found")
    return product

# Advanced: custom exception handler
class SAP4xxError(Exception):
    def __init__(self, message: str, sap_code: str):
        self.message = message
        self.sap_code = sap_code

@app.exception_handler(SAP4xxError)
async def sap_error_handler(request: Request, exc: SAP4xxError):
    return JSONResponse(
        status_code=400,
        content={"error": exc.message, "sap_code": exc.sap_code}
    )
```

Pydantic validation failures are handled automatically (422). Use `HTTPException` for resource-not-found. Use custom handlers for domain-specific errors like SAP OData errors.

> One-liner: raise `HTTPException` for simple cases; register `@app.exception_handler` for custom exception types with richer error responses.
