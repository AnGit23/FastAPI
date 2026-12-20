# Chapter 07–11 — Interview Questions: Database

> Q03 (DB connections), Q11 (dependency injection), Q19 (ORM/SQLAlchemy) from the main list.

---

## Q19: How does FastAPI integrate with SQLAlchemy ORM?

**SQLAlchemy provides the ORM layer; FastAPI's `Depends` injects per-request sessions cleanly.**

Three files:
1. `database.py` — engine + `SessionLocal` + `get_db()` generator + `Base`
2. `database_models.py` — ORM table classes (extend `Base`)
3. `main.py` — routes with `db: Session = Depends(get_db)`

```python
# database.py
engine = create_engine("sqlite:///./app.db")
SessionLocal = sessionmaker(bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# main.py
@app.post("/products")
def create(product: Product, db: Session = Depends(get_db)):
    db_obj = ProductDB(**product.model_dump())
    db.add(db_obj)
    db.commit()
    db.refresh(db_obj)
    return db_obj
```

Pydantic handles HTTP validation. SQLAlchemy handles DB persistence. They meet at `model_dump()` → ORM constructor and at ORM object → route return value (FastAPI auto-serializes).

> One-liner: `Depends(get_db)` gives each request its own session; `model_dump()` bridges Pydantic→ORM; SQLAlchemy handles all SQL.

---

## Q03: How do you manage database connections in FastAPI?

**Use a `get_db()` generator with `yield` as a FastAPI dependency. One session per request; always closed in `finally`.**

```python
def get_db():
    db = SessionLocal()     # open session
    try:
        yield db            # provide to route
    finally:
        db.close()          # close even if route raises exception

@app.get("/products")
def get_all(db: Session = Depends(get_db)):
    return db.query(ProductDB).all()
```

The `finally` block is critical: without it, an exception in the route would leave the session open (connection leak). Over time, leaked sessions exhaust the DB connection pool and the app stops accepting requests.

For high-traffic production: use SQLAlchemy's `create_engine(pool_size=20, max_overflow=10)` to configure a connection pool — opening a new connection per request is expensive.

> One-liner: `yield` in `get_db()` = "give session to route, then run finally no matter what." Prevents connection leaks.

---

## Q11: What is dependency injection in FastAPI?

**`Depends()` is FastAPI's DI mechanism — declare what your route needs; FastAPI provides it.**

```python
# Simple: provide a DB session
def get_db(): ...

@app.get("/products")
def get_all(db: Session = Depends(get_db)): ...

# Advanced: chain dependencies
def get_current_user(token: str = Depends(oauth2_scheme)): ...
def require_admin(user = Depends(get_current_user)): ...

@app.delete("/products/{id}")
def delete(id: int, admin = Depends(require_admin)): ...
```

FastAPI builds a dependency graph, resolves each dependency in order, and injects results. If any dependency raises `HTTPException`, the route doesn't run.

**SAP agent:** We use `Depends` for config loading and service clients, not for DB sessions (our PoC uses MemorySaver for state, not SQLAlchemy).

Benefits vs alternatives:
| | Depends | Global variable | Class __init__ |
|---|---|---|---|
| Per-request lifecycle | ✓ | ✗ | ✗ |
| Testable (override in tests) | ✓ | ✗ | Partial |
| Works with async | ✓ | N/A | Partial |

> One-liner: `Depends()` declares what a route needs. FastAPI resolves, injects, and cleans up automatically — no boilerplate.
