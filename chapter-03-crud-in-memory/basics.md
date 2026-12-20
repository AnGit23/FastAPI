# Chapter 03 — Basics: CRUD In-Memory

> CRUD operations on an in-memory list (no database). The simplest way to understand REST patterns.
> Doubts: [doubts.md](doubts.md) | Interview questions: [interview-questions.md](interview-questions.md)

---

## Why in-memory CRUD first?

No DB setup, no migrations, no SQL — just Python lists and dicts. This isolates the FastAPI concepts (routing, Pydantic, HTTP methods) from database complexity. The patterns here are identical to database-backed endpoints; only the data layer changes.

---

## The Product model

```python
# models.py
from pydantic import BaseModel
from typing import Optional

class Product(BaseModel):
    id: int
    name: str
    price: float
    description: Optional[str] = None
```

---

## The in-memory "database"

```python
# main.py
products = []   # global list — lives in RAM, reset on restart
```

This is the simplest possible persistence: a Python list. Data disappears when the server restarts.

---

## CRUD endpoints

```python
from fastapi import FastAPI, HTTPException
from models import Product

app = FastAPI()
products = []

# READ ALL — GET /products
@app.get("/products")
def get_products():
    return products

# READ ONE — GET /products/{id}
@app.get("/products/{id}")
def get_product(id: int):
    for p in products:
        if p.id == id:
            return p
    raise HTTPException(status_code=404, detail="Product not found")

# CREATE — POST /products
@app.post("/products", status_code=201)
def create_product(product: Product):
    products.append(product)
    return product

# UPDATE — PUT /products/{id}
@app.put("/products/{id}")
def update_product(id: int, updated: Product):
    for i, p in enumerate(products):
        if p.id == id:
            products[i] = updated
            return updated
    raise HTTPException(status_code=404, detail="Product not found")

# DELETE — DELETE /products/{id}
@app.delete("/products/{id}")
def delete_product(id: int):
    for i, p in enumerate(products):
        if p.id == id:
            del products[i]
            return {"message": "deleted"}
    raise HTTPException(status_code=404, detail="Product not found")
```

---

## Path parameters vs query parameters

**Path parameter** — part of the URL path, identifies a specific resource:
```
GET /products/42
              ↑ path param: id = 42
```

**Query parameter** — after `?`, optional filtering:
```
GET /products?min_price=100&in_stock=true
              ↑ query params: min_price=100, in_stock=true
```

In FastAPI:
```python
@app.get("/products/{id}")            # id is a path param
def get_product(id: int): ...

@app.get("/products")
def get_products(                     # these are query params
    min_price: float = 0,
    in_stock: Optional[bool] = None
): ...
```

**Rule:** Path params = required, identify the resource. Query params = optional, filter/sort the collection.

---

## HTTP status codes for CRUD

| Operation | Success status | FastAPI default |
|---|---|---|
| GET (read) | 200 OK | auto |
| POST (create) | 201 Created | must specify: `status_code=201` |
| PUT (update) | 200 OK | auto |
| DELETE | 200 OK or 204 No Content | auto (200) |
| Not found | 404 Not Found | must raise HTTPException |

---

## `enumerate()` — why use it for update/delete?

```python
for i, p in enumerate(products):   # i = index, p = Product object
    if p.id == id:
        products[i] = updated      # modify at index
```

We need both the item (`p`) to compare the id AND the index (`i`) to modify/remove the list entry. `enumerate()` gives both in one loop — no need to track a separate counter.

---

## `del products[i]` vs `products.remove(p)`

| | `del products[i]` | `products.remove(p)` |
|---|---|---|
| Input | Index (integer) | The object itself |
| Speed | O(1) find, O(n) shift | O(n) search + O(n) shift |
| Safe when | You have the index from `enumerate()` | You have the exact object |

Using `del products[i]` after `enumerate()` is the standard pattern here: we already have the index, so no need to search again.

---

## Why can't we test POST in a browser address bar?

The browser address bar only sends GET requests. POST requires a request body (JSON), which the address bar cannot send.

Options to test POST:
1. **Swagger UI** — `localhost:8000/docs` has a form for every endpoint (best for learning)
2. **curl** — `curl -X POST localhost:8000/products -H "Content-Type: application/json" -d '{"id":1,"name":"Laptop","price":999}'`
3. **httpie** — `http POST localhost:8000/products id=1 name=Laptop price:=999`
4. **Postman / Thunder Client (VS Code)** — GUI tools

---

## SAP agent context

Our FI check agent has the same CRUD pattern, but calling SAP S4 OData instead of an in-memory list:

```python
@app.post("/fi-check")
def run_fi_check(request: FICheckRequest):
    # "read" = call S4 OData FI Documents endpoint
    # "create" = post back to agent memory (MemorySaver)
    result = agent.invoke(request.company_code, request.posting_date)
    return FICheckResponse(status="ok", result=result)
```

The pattern is identical: Pydantic validates in, route handler runs logic, Pydantic serializes out.
