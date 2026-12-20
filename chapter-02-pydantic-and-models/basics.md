# Chapter 02 — Basics: Pydantic & Data Models

> This chapter covers how FastAPI validates request/response data using Pydantic.
> Interview questions: [interview-questions.md](interview-questions.md)

---

## What is Pydantic?

Pydantic is a Python data validation library. You define a model class with typed fields; Pydantic validates incoming data against those types and raises a clear error if anything is wrong.

FastAPI uses Pydantic for:
- Validating JSON request bodies (auto-parsed from bytes → Python objects)
- Serializing Python objects → JSON responses
- Powering Swagger UI (the interactive docs at `/docs`)

```python
from pydantic import BaseModel

class Product(BaseModel):
    id: int
    name: str
    price: float
    in_stock: bool = True  # optional field with default
```

---

## How to use a Pydantic model in a route

```python
@app.post("/products")
def create_product(product: Product):   # FastAPI reads JSON body → Product
    return product                      # FastAPI serializes Product → JSON
```

What FastAPI does automatically:
1. Reads raw JSON bytes from the HTTP request body
2. Parses them into a Python dict
3. Validates: is `id` an int? is `name` a string? etc.
4. If valid: passes a `Product` instance to your function
5. If invalid: returns HTTP 422 with a clear error message
6. When you `return product`, serializes it back to JSON

---

## Model vs Schema terminology

In this codebase:
- **Pydantic model** = how data looks "over the wire" (HTTP layer) — defined in `models.py`
- **SQLAlchemy model** = how data looks "in the database" — defined in `database_models.py`

Both use the word "model". Knowing which is which matters: Pydantic handles validation, SQLAlchemy handles persistence.

---

## Field validators

Add validation logic beyond just types:

```python
from pydantic import BaseModel, field_validator

class Product(BaseModel):
    name: str
    price: float

    @field_validator("price")
    @classmethod
    def price_must_be_positive(cls, v: float) -> float:
        if v <= 0:
            raise ValueError("price must be > 0")
        return v
```

`@field_validator` runs after type checking. Use for business rules (price > 0, name not empty, etc.).

---

## Model validators

For cross-field validation (validate after all fields are set):

```python
from pydantic import model_validator

class DateRange(BaseModel):
    start_date: str
    end_date: str

    @model_validator(mode="after")
    def end_after_start(self) -> "DateRange":
        if self.end_date < self.start_date:
            raise ValueError("end_date must be >= start_date")
        return self
```

`mode="after"` runs after all individual fields are validated and assigned.

---

## Optional fields and defaults

```python
from pydantic import BaseModel
from typing import Optional

class Product(BaseModel):
    id: int
    name: str
    price: float
    description: Optional[str] = None   # caller can omit this
    in_stock: bool = True               # default is True
```

If the JSON body omits `description`, it defaults to `None` — no error. If it omits `id`, Pydantic raises 422.

---

## Pydantic in our SAP agent (fi_check_agent_ext)

Our agent uses Pydantic for all API schemas:

```python
# Request body for the FI check endpoint
class FICheckRequest(BaseModel):
    company_code: str
    posting_date: str
    agent_query: Optional[str] = None

# Response body
class FICheckResponse(BaseModel):
    status: str
    result: str
    documents: list[dict]
```

FastAPI validates that `company_code` and `posting_date` are present and are strings before our LangGraph agent runs — preventing malformed queries from ever reaching the SAP S4 OData calls.

---

## Common validation errors (422 Unprocessable Entity)

| Input problem | Pydantic error message |
|---|---|
| `id` sent as `"abc"` instead of int | `value is not a valid integer` |
| Required field missing from JSON | `field required` |
| `price` sent as negative | `price must be > 0` (custom) |
| Wrong JSON structure (array instead of object) | `value is not a valid dict` |

FastAPI returns 422 for Pydantic failures, never 400 or 500.
