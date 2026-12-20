# Chapter 04 — Basics: Swagger UI & Testing

> Swagger is FastAPI's built-in interactive API browser — test every endpoint without Postman.
> Doubts: [doubts.md](doubts.md) | Interview questions: [interview-questions.md](interview-questions.md)

---

## What is Swagger UI?

Swagger (standardised as OpenAPI) is an **auto-generated interactive documentation page** at `localhost:8000/docs`. FastAPI generates it for free — no extra install, no extra code.

Three URLs every FastAPI app exposes automatically:

| URL | What it shows | Use case |
|---|---|---|
| `localhost:8000/docs` | Swagger UI — interactive forms | Development + testing |
| `localhost:8000/redoc` | ReDoc — read-only, cleaner layout | Sharing with API consumers |
| `localhost:8000/openapi.json` | Raw OpenAPI JSON schema | Consumed by tools (Postman, code generators) |

---

## Why Swagger appears automatically

Swagger is powered by **Pydantic models**. When a route parameter is typed as a Pydantic `BaseModel`, FastAPI knows every field name and type at startup — this populates the Swagger form.

```python
class Product(BaseModel):
    id: int
    name: str
    price: float
```

Swagger sees: `id` (integer), `name` (string), `price` (number). It generates a form with exactly these fields and their types shown.

**Without Pydantic** (plain Python class): Swagger shows only `"string"` for the entire request body — no field names, no types.

---

## How to test a POST endpoint in Swagger

1. Go to `localhost:8000/docs`
2. Find the POST endpoint → click to expand
3. Click **Try it out**
4. Edit the JSON template (pre-filled from your Pydantic model)
5. Click **Execute**
6. See: response body, status code, response headers
7. Swagger also shows the equivalent `curl` command underneath

This is the main way to test POST/PUT/DELETE during development — the browser address bar can only send GET.

---

## Swagger vs other testing tools

| Tool | Setup | Methods | Body support | Best for |
|---|---|---|---|---|
| **Swagger UI** (`/docs`) | Zero — built in | All | Form + JSON | Daily development |
| **ReDoc** (`/redoc`) | Zero — built in | Read-only | No | Documentation sharing |
| **curl** | Terminal | All | `-d '{...}'` | Scripting, CI |
| **httpie** | `pip install httpie` | All | Cleaner syntax | Quick terminal tests |
| **Postman** | GUI app install | All | Full GUI | Team sharing, collections |
| **Thunder Client** | VS Code extension | All | Full GUI | Staying inside VS Code |
| **pytest + TestClient** | `pip install httpx` | All | Python dict | Automated test suites |

---

## How GET and POST share the same URL path

FastAPI routes match on **path AND HTTP method** — both must match.

```python
@app.get("/products")          # GET /products → list all
def get_all(): ...

@app.post("/products")         # POST /products → create one
def create(product: Product): ...
```

These are two separate route registrations: `(GET, /products)` and `(POST, /products)`. The router sees them as distinct. Calling `GET /products` never touches the POST handler and vice versa.

If you call `DELETE /products` (not registered) → `405 Method Not Allowed`.
If you call `GET /nonexistent` → `404 Not Found`.

---

## Correct status code for POST: 201 not 200

| Code | Meaning | When to use |
|---|---|---|
| 200 OK | Succeeded, returning existing data | GET, PUT |
| 201 Created | Succeeded AND created a new resource | POST |

```python
from fastapi import FastAPI, status

@app.post("/products", status_code=status.HTTP_201_CREATED)
def create_product(product: Product):
    products.append(product)
    return product
```

`status.HTTP_201_CREATED` is a constant (integer `201`) from FastAPI — self-documenting and avoids raw number typos. The tutorial uses `200` by default, which works but is not semantically correct.

---

<img width="2338" height="1158" alt="image" src="https://github.com/user-attachments/assets/34ed57e6-e0fb-4b93-85a6-04064537f493" />


<img width="1139" height="1197" alt="image" src="https://github.com/user-attachments/assets/d1ffbf9e-df49-4053-a82f-e6b4b007cc06" />


## OpenAPI schema — what it is

`localhost:8000/openapi.json` returns the machine-readable description of your entire API:

```json
{
  "openapi": "3.1.0",
  "info": { "title": "FastAPI", "version": "0.1.0" },
  "paths": {
    "/products": {
      "get": { "summary": "Get Products", "responses": { "200": {...} } },
      "post": { "summary": "Create Product", "requestBody": {...}, "responses": { "201": {...} } }
    }
  },
  "components": {
    "schemas": {
      "Product": {
        "properties": {
          "id": { "type": "integer" },
          "name": { "type": "string" },
          "price": { "type": "number" }
        }
      }
    }
  }
}
```

Swagger UI reads this JSON and renders the interactive page. Postman can import it directly (File → Import → Link → paste the openapi.json URL).

---

## Automated testing with TestClient

For CI pipelines, use FastAPI's `TestClient` instead of a running server:

```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_get_products():
    r = client.get("/products")
    assert r.status_code == 200
    assert isinstance(r.json(), list)

def test_create_product():
    r = client.post("/products", json={"id": 1, "name": "Laptop", "price": 999.0})
    assert r.status_code == 201
    assert r.json()["name"] == "Laptop"

def test_product_not_found():
    r = client.get("/products/9999")
    assert r.status_code == 404
```

Run with: `pytest test_main.py` (install: `pip install pytest httpx`).

`TestClient` makes real HTTP requests in-process — no server needed, no port binding.

---

## SAP agent context

Our `fi_check_agent_ext` Swagger docs at `/docs` show the `FICheckRequest` schema automatically — Joule developers can see what fields to send without reading source code. In BTP production, we disable the docs endpoint for security:

```python
app = FastAPI(docs_url=None, redoc_url=None)   # disable in production
# or
app = FastAPI(docs_url="/docs" if DEBUG else None)
```
