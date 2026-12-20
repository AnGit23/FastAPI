# Chapter 04 — Doubts: Swagger & Testing

> Questions that came up during the Swagger and testing sections.

---

## Why can't I test POST from the browser address bar?

The browser address bar **always sends GET**. POST requires a request body (JSON), which the address bar physically cannot send — it can only encode parameters into the URL as query strings, and that is GET territory.

```
http://localhost:8000/products          ← GET only
http://localhost:8000/products?id=1     ← still GET (query param)
```

To send a POST body you need a tool that lets you set the method AND the body:
- **Swagger UI** at `localhost:8000/docs` — built into FastAPI, zero setup
- **curl** in terminal — `-X POST -d '{...}'`
- **Postman / Thunder Client** — GUI tools

---

## Why does Swagger auto-fill a JSON template for POST?

Swagger reads the **Pydantic model** attached to your route and generates an example JSON from it. If your model is:

```python
class Product(BaseModel):
    id: int
    name: str
    price: float
```

Swagger shows:
```json
{
  "id": 0,
  "name": "string",
  "price": 0
}
```

The defaults (`0`, `"string"`) are Swagger placeholders — replace them before clicking Execute. Without a Pydantic model (plain class), Swagger shows a blank text box with no field hints.

---

## Why did `del fi_documents[i]` crash? The fix with `enumerate()`

The crash was not a syntax error. The bug was using the wrong loop variable as the list index:

```python
# BUG — `i` here is a FIDocument object, not an integer
for i in fi_documents:
    if i.id == id:
        del fi_documents[i]   # TypeError: list indices must be integers, not FIDocument
```

Python's `for item in list` gives you the **objects**, never their positions. The variable name `i` looks like an index but it's just a variable name — it holds the object.

Fix: use `enumerate()` to get both index AND object:

```python
# CORRECT — i is 0, 1, 2... and doc is the FIDocument object
for i, doc in enumerate(fi_documents):
    if doc.id == id:
        del fi_documents[i]   # i is an integer — works
        break
```

---

## `del list[i]` vs `list.pop(i)` — which to use for DELETE?

Both remove the item at position `i`. The difference:

| | `del fi_documents[i]` | `fi_documents.pop(i)` |
|---|---|---|
| Removes at index | ✓ | ✓ |
| Returns removed item | ✗ | ✓ |
| Use when | just delete, no need to return | want to return the deleted doc in response |

For a DELETE endpoint that returns the deleted item:
```python
removed = fi_documents.pop(i)
return removed   # returns the deleted document to the client
```

---

## What is the difference between `/documents` and `/document` in the tutorial?

The speaker used both in the same tutorial — it's a naming inconsistency, not a FastAPI concept:

- `GET /documents` → returns the list (plural makes sense)
- `POST /document` → creates one (singular used here, though plural is more standard)

**REST convention** (industry standard): use plural for the collection URL for all operations:

```
GET    /products         → list all
POST   /products         → create one
GET    /products/{id}    → get one
PUT    /products/{id}    → update one
DELETE /products/{id}    → delete one
```

The important thing is consistency within your own API. FastAPI enforces nothing — the convention is yours to follow.

---

## Why does the tutorial `"product not found"` return 200 instead of 404?

```python
@app.get("/product/{id}")
def get_product(id: int):
    for product in products:
        if product.id == id:
            return product
    return "product not found"   # HTTP 200, not 404
```

Returning a plain string from a route defaults to HTTP 200. The server responded successfully — it just chose to put an error message in the body instead of using the proper status code.

This is incorrect by REST standards. The correct pattern:

```python
from fastapi import HTTPException

@app.get("/product/{id}")
def get_product(id: int):
    for product in products:
        if product.id == id:
            return product
    raise HTTPException(status_code=404, detail="Product not found")
    # → HTTP 404, body: {"detail": "Product not found"}
```

The speaker introduced this improvement in a later chapter. During early tutorial stages, the string return is fine for understanding the routing concept.

---

## Can I import Swagger into Postman?

Yes. `localhost:8000/openapi.json` is the raw schema. In Postman:
1. File → Import
2. Select "Link"
3. Paste `http://localhost:8000/openapi.json`
4. Postman generates a full collection with all endpoints, request bodies, and example values

This is useful when handing off an API to a frontend team who prefer Postman over Swagger.

---

## How do I disable Swagger in production?

Swagger UI exposes your API structure publicly. In production, disable it:

```python
import os

app = FastAPI(
    docs_url="/docs" if os.getenv("ENVIRONMENT") == "development" else None,
    redoc_url=None   # disable ReDoc too
)
```

Our SAP agent on BTP: docs disabled in production. Only enabled locally with `ENVIRONMENT=development` in `.env`.
