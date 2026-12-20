# Chapter 03 — Interview Questions: CRUD & HTTP

> Q08 (middleware/HTTP), Q09 (ASGI vs WSGI), Q16 (path vs query params) from the main list.

---

## Q16: What is the difference between path parameters and query parameters in FastAPI?

**Path params = required identifiers in the URL path. Query params = optional filters after `?`.**

```python
# Path param — in the route pattern itself
@app.get("/products/{id}")
def get_product(id: int): ...          # id MUST be in URL

# Query param — only in function signature, not in route
@app.get("/products")
def get_products(
    min_price: float = 0,              # optional (has default)
    category: Optional[str] = None    # optional (None = not filtered)
): ...
```

Calling them:
```
GET /products/42              → id=42 (path param — required)
GET /products?min_price=100   → min_price=100.0 (query param — optional)
```

Validation is automatic for both: `id: int` rejects `/products/abc` with 422. FastAPI knows which is which purely from whether the name appears in the route pattern `{...}`.

> One-liner: Path param = `{id}` in route string = required. Query param = function default = optional. FastAPI auto-validates both from the type hint.

---

## Q08: What is middleware in FastAPI? Give an example.

**Middleware is a function that runs before every request reaches your route handler AND after every response leaves it — a "wrapper" around all endpoints.**

```
Request → Middleware → Route handler → Middleware → Response
```

Built-in middleware example (CORS):
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],   # allow React frontend
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Custom middleware for timing:
```python
import time
from fastapi import Request

@app.middleware("http")
async def log_timing(request: Request, call_next):
    start = time.time()
    response = await call_next(request)   # let route handler run
    duration = time.time() - start
    print(f"{request.method} {request.url.path} took {duration:.3f}s")
    return response
```

Common middleware uses: logging, timing, CORS headers, auth token extraction, rate limiting, request ID injection.

> One-liner: Middleware wraps all routes — runs pre-request and post-response logic without touching individual route handlers.

---

## Q09: What is the difference between ASGI and WSGI?

**WSGI = synchronous (one request at a time per worker). ASGI = async (thousands of concurrent requests per worker).**

| | WSGI | ASGI |
|---|---|---|
| Era | Python 2 / early Python 3 | Python 3.5+ async/await |
| Concurrency | One request blocks until complete | Multiple requests in flight concurrently |
| Framework | Django (traditional), Flask | FastAPI, Starlette, Django 4+ |
| Server | Gunicorn, uWSGI | Uvicorn, Hypercorn, Daphne |
| I/O handling | Thread pool (each request = one thread) | Event loop (CPU switches while awaiting) |

**SAP agent example:**
Our agent calls SAP S4 OData (network I/O) and AI Core (network I/O). With WSGI, each request would hold a thread while waiting. With ASGI + `async def`, the event loop handles 100 concurrent agent sessions on the same thread.

> One-liner: WSGI blocks per request (old Flask/Django way). ASGI is async — the event loop handles thousands of concurrent I/O-bound requests without spawning thousands of threads.
