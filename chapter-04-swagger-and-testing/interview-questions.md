# Chapter 04 — Interview Questions: Swagger & Testing

---

## What is Swagger UI in FastAPI? How is it generated?

**Swagger UI is an auto-generated interactive API browser at `/docs`. FastAPI generates it from Pydantic models — no extra install or config.**

What it shows: every registered endpoint, path/query params with types, request body schema, example responses, status codes.

What you can do: "Try it out" → fill form → "Execute" → see real response + equivalent curl command.

**How it's generated:**
1. At startup, FastAPI reads all registered routes and their Pydantic type hints
2. It builds an OpenAPI JSON schema (available at `/openapi.json`)
3. Swagger UI JavaScript reads that schema and renders the interactive page

```python
class Product(BaseModel):
    id: int
    name: str
    price: float

@app.post("/products")
def create(product: Product): ...
# → Swagger shows: POST /products form with id(int), name(str), price(float)
```

> One-liner: Pydantic defines the schema → FastAPI builds OpenAPI JSON → Swagger renders it. Free, automatic, zero config.

---

## What is the difference between Swagger UI, ReDoc, and OpenAPI JSON?

| URL | Name | Purpose |
|---|---|---|
| `/docs` | Swagger UI | Interactive — test endpoints, fill forms, see responses |
| `/redoc` | ReDoc | Read-only — cleaner layout for documentation sharing |
| `/openapi.json` | OpenAPI schema | Machine-readable — Postman, code generators, CI tools consume this |

All three are auto-generated from the same source: your routes + Pydantic models.

> One-liner: Swagger = interactive testing. ReDoc = clean documentation. OpenAPI JSON = raw schema for tools.

---

## How do you test a FastAPI endpoint without Postman or a running server?

**Use `TestClient` from `fastapi.testclient` — makes real HTTP requests in-process.**

```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_get_products():
    r = client.get("/products")
    assert r.status_code == 200

def test_create_product():
    r = client.post("/products", json={"id": 1, "name": "Laptop", "price": 999.0})
    assert r.status_code == 201
    assert r.json()["name"] == "Laptop"

def test_not_found():
    r = client.get("/products/9999")
    assert r.status_code == 404
```

Run: `pytest test_main.py`
Install: `pip install pytest httpx` (TestClient needs httpx internally)

`TestClient` does not start a real server — it calls the ASGI app directly in-process. No port needed. Used in CI pipelines.

> One-liner: `TestClient(app)` lets you make real HTTP requests in-process. No server, no port, works in pytest.

---

## What is the correct HTTP status code for a POST (create) response?

**201 Created** — not 200 OK.

| Code | Semantics | FastAPI default |
|---|---|---|
| 200 OK | Succeeded, returning existing data | Yes (default for all routes) |
| 201 Created | Succeeded AND a new resource was created | Must specify explicitly |

```python
from fastapi import status

@app.post("/products", status_code=status.HTTP_201_CREATED)
def create_product(product: Product):
    products.append(product)
    return product
```

`status.HTTP_201_CREATED` is a named constant for integer `201` — avoids raw number typos, shows intent in code review.

> One-liner: POST that creates should return 201. FastAPI defaults to 200 — override with `status_code=201` or `status_code=status.HTTP_201_CREATED`.

---

## How does FastAPI route a request when GET and POST share the same path?

**Routes are matched on path AND method. `(GET, /products)` and `(POST, /products)` are two separate registrations.**

```python
@app.get("/products")          # entry 1: GET + /products
def get_all(): ...

@app.post("/products")         # entry 2: POST + /products
def create(product: Product): ...
```

FastAPI's router table:
```
(GET,    /products)      → get_all()
(POST,   /products)      → create()
(GET,    /products/{id}) → get_one()
(DELETE, /products/{id}) → delete()
```

If method matches path but method is not registered → `405 Method Not Allowed`.
If path is not registered at all → `404 Not Found`.

> One-liner: Path alone doesn't identify a route. Method + path together do. Same path, different method = two completely separate handlers.
