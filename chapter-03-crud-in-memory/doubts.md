# Chapter 03 — Doubts: CRUD In-Memory

> Questions that came up during the CRUD chapter.

---

## Why use `enumerate()` instead of a range loop?

You need both the item (to match `id`) and the index (to do `del products[i]`). Three equivalent options:

```python
# Option 1: enumerate — recommended
for i, p in enumerate(products):
    if p.id == id:
        del products[i]
        break

# Option 2: range — verbose
for i in range(len(products)):
    if products[i].id == id:
        del products[i]
        break

# Option 3: list comprehension — creates new list (not in-place)
products[:] = [p for p in products if p.id != id]
```

`enumerate()` is the Python idiom. It is readable and directly gives you both things you need.

---

## Why is POST status 201 and not 200?

| Code | Meaning | When |
|---|---|---|
| 200 OK | Request succeeded, returning existing data | GET, PUT |
| 201 Created | Request succeeded AND a new resource was created | POST |
| 204 No Content | Request succeeded, nothing to return | DELETE (sometimes) |

201 tells the client "something new now exists on the server". This matters for clients that need to know whether to update their local cache/state.

FastAPI defaults to 200. For POST, add `status_code=201`:
```python
@app.post("/products", status_code=201)
def create_product(product: Product):
    ...
```

---

## Why can't I test POST from the browser address bar?

The browser address bar only sends HTTP GET requests. POST requires:
1. HTTP method set to POST
2. Request body (JSON payload)
3. `Content-Type: application/json` header

None of these can be set from the address bar.

Use Swagger UI (`localhost:8000/docs`) — it generates a form for every endpoint automatically from your Pydantic models.

---

## What is the difference between path parameters and query parameters?

```
GET /products/42?color=red&in_stock=true
              ↑              ↑
        path param       query params
```

| | Path param | Query param |
|---|---|---|
| Location | In the URL path | After `?` |
| Required? | Always required | Optional (can have default) |
| Purpose | Identify a specific resource | Filter, sort, paginate |
| FastAPI syntax | `def get(id: int)` after `{id}` in path | `def get(color: str = "all")` with no path declaration |

**SAP example:**
```
GET /fi-documents/4500000001?company_code=1000&fiscal_year=2024
                 ↑                       ↑
           document number          filter params
```

---

## Does `del products[i]` during `enumerate()` cause problems?

**Only if you continue iterating after the delete.** Since we immediately `break` (or `return`) after the delete, the list shift does not affect anything.

Never delete from a list while iterating without breaking:
```python
# BAD — skips items after deletion
for i, p in enumerate(products):
    if p.price < 0:
        del products[i]   # shifts all subsequent items left — next item gets skipped

# GOOD — use list comprehension for filtering
products[:] = [p for p in products if p.price >= 0]
```

---

## Why does returning a Pydantic object from a route work as JSON?

FastAPI calls `.model_dump()` on the Pydantic object (or uses `jsonable_encoder`) to convert it to a plain dict, then serializes that dict to JSON bytes and sends it as the HTTP response body with `Content-Type: application/json`.

You never need to call `json.dumps()` yourself.
