# Chapter 02 — Interview Questions: Pydantic & Models

> Q04 and Q17 from the main interview questions list.

---

## Q17: What is Pydantic and how does FastAPI use it?

**Pydantic is a Python data validation library that FastAPI uses for automatic request/response validation and OpenAPI schema generation.**

When you define a Pydantic model as a route parameter type:
1. FastAPI reads the HTTP request body (raw bytes → Python dict)
2. Pydantic validates against the model's field types and validators
3. Invalid input → automatic HTTP 422 response with specific error details
4. Valid input → clean Python object passed to your function

Additional uses:
- Return type hints → Pydantic serializes Python objects to JSON response
- Pydantic models → automatically appear in Swagger UI (`/docs`) with example schemas
- `model_config = ConfigDict(from_attributes=True)` → convert SQLAlchemy ORM objects to Pydantic

> One-liner: Pydantic validates in, serializes out, and documents automatically — removing all boilerplate data handling code.

---

## Q04: How does FastAPI validate incoming request data?

**FastAPI delegates all validation to Pydantic. You declare types; FastAPI+Pydantic enforce them.**

Validation layers:
1. **Type validation** — `price: float` rejects `"abc"`, accepts `42.5` and `42` (auto-converts int→float)
2. **Field validators** — `@field_validator("price")` for single-field business rules (must be positive)
3. **Model validators** — `@model_validator(mode="after")` for cross-field rules (end_date > start_date)
4. **Path/query params** — FastAPI validates these inline from function parameter types
5. **Response models** — `response_model=ProductOut` strips fields not in the output model

Failure response: HTTP 422 Unprocessable Entity with a JSON body listing every failing field and why.

> One-liner: Declare types on your Pydantic model; FastAPI + Pydantic handle parsing, validation, error responses, and docs automatically.

---

## Q15: What is the difference between a field validator and a model validator?

| | `@field_validator` | `@model_validator` |
|---|---|---|
| **Scope** | One specific field | All fields together |
| **Runs** | After that field's type check | After all fields are validated |
| **Use case** | "price must be > 0" | "end_date must be after start_date" |
| **Mode** | N/A (always per-field) | `mode="before"` or `mode="after"` |
| **Access** | Only the one field's value | The full model instance (`self.field`) |

```python
class DateRange(BaseModel):
    start: str
    end: str

    @field_validator("start")
    @classmethod
    def start_must_be_8_chars(cls, v):  # single field rule
        if len(v) != 8:
            raise ValueError("must be YYYYMMDD")
        return v

    @model_validator(mode="after")
    def end_after_start(self):  # cross-field rule
        if self.end < self.start:
            raise ValueError("end must be >= start")
        return self
```

> One-liner: `@field_validator` = one field rule; `@model_validator(after)` = whole-object rule.
