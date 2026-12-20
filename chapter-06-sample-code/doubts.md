# Chapter 06 — Doubts: Database with SQLAlchemy

> Questions from the database chapters.

---

## Why two separate model files — `models.py` and `database_models.py`?

**They serve different layers:**

| File | Framework | Purpose |
|---|---|---|
| `models.py` | Pydantic (`BaseModel`) | HTTP layer: validates request JSON, serializes response JSON |
| `database_models.py` | SQLAlchemy (`Base`) | DB layer: defines SQL table structure |

You need both because:
- Pydantic knows HTTP (JSON types, optional fields, validators)
- SQLAlchemy knows SQL (column types, indexes, foreign keys, relationships)
- They often differ: DB has `created_at`, `updated_at` columns that you don't expose in the API

```python
# models.py — what the client sends/receives
class Product(BaseModel):
    name: str
    price: float

# database_models.py — what the DB table looks like
class ProductDB(Base):
    __tablename__ = "products"
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String)
    price = Column(Float)
    created_at = Column(DateTime, default=datetime.now)   # never in Pydantic
```

---

## What does `model_dump()` do? When was it `.dict()`?

`model_dump()` converts a Pydantic model instance to a plain Python dict:

```python
product = Product(name="Laptop", price=999.0)
product.model_dump()
# → {"name": "Laptop", "price": 999.0}
```

**Version history:**
- Pydantic v1 (older): `.dict()`
- Pydantic v2 (current): `.model_dump()` — `.dict()` still works but is deprecated

FastAPI 0.100+ ships with Pydantic v2. If you see `.dict()` in older tutorials, it's the same as `.model_dump()`.

---

## Why does SQLite work without a running DB server?

SQLite is a **file-based** database — the entire database is a single `.db` file on disk. No separate server process needed.

```
SQLite: `fastapi-demo.db` (file on disk) ← direct file access
PostgreSQL: needs `pg_ctl start` to run a server process first
HANA: runs on SAP's cloud infrastructure, accessed over network
```

SQLite is perfect for learning/prototyping (zero setup). For production: PostgreSQL or SAP HANA.

---

## What is `db.refresh()` and why is it needed?

After `db.commit()`, SQLAlchemy detaches the in-memory object from the database session. The in-memory object no longer reflects the DB state (e.g., auto-generated `id` is still `None`).

`db.refresh(obj)` re-fetches that specific row from the DB into the in-memory object:

```python
db.add(new_product)
db.commit()
# new_product.id is None — not yet loaded from DB

db.refresh(new_product)
# new_product.id = 42 — now has the DB-generated value
return new_product   # safe to serialize now
```

You only need `refresh()` after operations that trigger DB-side generation (auto-increment IDs, default timestamps, sequences).

---

## Why does SQLite need `check_same_thread=False`?

SQLite normally enforces that only the thread that created the connection can use it. FastAPI's async worker may access the DB from a different thread context.

```python
engine = create_engine(
    "sqlite:///./app.db",
    connect_args={"check_same_thread": False}   # SQLite-specific
)
```

This is a SQLite-only workaround. PostgreSQL, HANA, and other databases don't need it — they handle concurrent connections natively.

---

## If we use HANA, what exactly changes?

Only 4 things in `database.py`:

```python
# 1. Install: pip install sqlalchemy-hana hdbcli

# 2. Change DATABASE_URL
DATABASE_URL = "hana+hdbcli://DBADMIN:password@host:443/SCHEMA"

# 3. Remove check_same_thread (not needed for HANA)
engine = create_engine(DATABASE_URL)

# 4. In database_models.py — change column types for SAP data
from sqlalchemy import Numeric, String

class FIDocumentDB(Base):
    amount = Column(Numeric(23, 2))    # SAP uses exact decimal
    posting_date = Column(String(8))   # YYYYMMDD format in SAP
```

Routes, Pydantic models, `Depends(get_db)`, and all business logic stay **identical**.

---

## What is Alembic and do we need it for this tutorial?

Alembic generates migration scripts when your database schema changes. For this tutorial, `Base.metadata.create_all(bind=engine)` in `main.py` creates tables automatically on startup.

`Base.metadata.create_all()` limitation: it only creates tables that don't exist. If you add a column to an ORM model, it **does not** alter the existing table — the new column silently doesn't appear in the DB.

Alembic solves this for production:
```bash
alembic revision --autogenerate -m "add description column"
alembic upgrade head
```

For the tutorial (development only, can delete the `.db` file and restart): `create_all()` is fine.
