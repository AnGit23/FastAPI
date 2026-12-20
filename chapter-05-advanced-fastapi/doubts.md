# Chapter 05 — Doubts: Advanced FastAPI

> D1–D7 from the interview questions video + async/CORS concepts.
> See also [../chapter-07-to-11-database/doubts.md](../chapter-07-to-11-database/doubts.md) for DB-specific doubts.

---

## D1: What is the difference between Starlette and Uvicorn?

They are **separate packages** with completely different roles:

| | Starlette | Uvicorn |
|---|---|---|
| Type | Python web framework | ASGI server binary |
| Installs with | `pip install fastapi` (auto) | `pip install uvicorn` (manual) |
| Does | Routing, middleware, HTTP objects | TCP connections, HTTP/HTTPS parsing |
| Analogy | The restaurant + kitchen | The building the restaurant is in |

```
Browser
  │  TCP + HTTP bytes
  ▼
Uvicorn      ← handles network, parses HTTP text into Python objects
  │  ASGI call
  ▼
Starlette     ← routing, Request/Response objects, middleware chain
  │  extends
  ▼
FastAPI       ← Pydantic validation, Swagger docs, decorator routes
  │  calls
  ▼
Your function
```

FastAPI wraps Starlette and adds Pydantic + OpenAPI. Starlette wraps Uvicorn via the ASGI interface. You could use Starlette + Uvicorn without FastAPI — but you'd lose auto-validation and Swagger docs.

---

## D2: What is I/O-bound vs CPU-bound?

**I/O-bound:** CPU is idle, waiting for data from outside (network, disk, DB).
**CPU-bound:** CPU is working continuously (calculations, transformations, ML training).

| Operation | Type | SAP agent example |
|---|---|---|
| Calling SAP S4 OData | I/O-bound | `GET /sap/opu/odata/...` — CPU waits for S4 response |
| Calling AI Core (LLM) | I/O-bound | LLM inference on remote server — CPU waits for stream |
| Calling HANA DB | I/O-bound | SQL query — CPU waits for HANA result |
| Parsing JSON response | CPU-bound | `json.loads()` — CPU works continuously |
| Formatting output string | CPU-bound | f-strings, `.format()` — CPU works continuously |

**Why this matters:** `async def` + `await` helps I/O-bound work. For CPU-bound, async provides no benefit — you need multiple processes (Gunicorn workers) or offload to a thread pool.

---

## D3: Why use `async def` for I/O operations?

With regular `def`: one thread blocks while waiting for the network. With `async def + await`: the event loop parks the coroutine and handles other requests while waiting.

```python
# async def — event loop serves others while awaiting S4 response
@app.post("/fi-check")
async def run_fi_check(request: FICheckRequest):
    result = await call_s4_odata(...)   # CPU parks here, loop serves others
    return FICheckResponse(result=result)
```

**Our agent uses `async def`** because all three external calls (S4 OData, AI Core LLM, HANA) are I/O-bound. 100 concurrent Joule users = 100 concurrent agent sessions, all handled on one thread.

---

## D4: Why doesn't our SAP agent use `Depends(get_db)`?

Three reasons — our PoC doesn't need connection pooling per-request:

| Component | Type | Why no Depends |
|---|---|---|
| `S4Connector` | Stateless HTTP | Creates one `httpx.AsyncClient` per call; no persistent connection |
| `MemorySaver` | In-RAM LangGraph | Lives in process memory; nothing to open/close per request |
| `AgentMemoryClient` | HANA client | Manages its own connection pool internally; no teardown needed in route |

If we ever move to SQLAlchemy + explicit sessions, then `Depends(get_db)` would be the correct pattern.

---

## D5: When would we use Background Tasks in our agent?

**We don't use them today, but here are the valid use cases if the agent grows:**

| Use case | Background? | Why |
|---|---|---|
| LLM inference | No | The result IS the response — user waits for it |
| Audit log to DB | Yes | Fire-and-forget: log after responding |
| Sending Slack notification | Yes | Don't delay response for a notification |
| Refreshing SAP token cache | Yes | Periodic background refresh |
| Writing to slow HANA audit table | Yes | Log after user gets answer |

The pattern for future reference:
```python
@app.post("/fi-check")
async def run_fi_check(request: FICheckRequest, bg: BackgroundTasks):
    result = await agent.invoke(request)
    bg.add_task(write_audit_log, request.company_code, result)
    return result
```

---

## D6: How is auth handled in our SAP agent? (critical for PoC)

Three separate auth layers — none of them are FastAPI OAuth2:

```
Joule
  │  SAP IAS JWT in Authorization header
  ▼
A2A Framework              ← validates IAS JWT (before our code runs)
  │  passes verified identity
  ▼
Our FastAPI app             ← receives already-authenticated request
  │
  ├─► SAP S4 OData         ← BTP Destination proxy handles auth transparently
  │   (X-destination-name: FI_EXT_S4 header)
  │
  └─► AI Core              ← service binding credentials in environment
      (ChatLiteLLM routes automatically)
```

We never write JWT validation code. The platform handles it. If you see `401 Unauthorized` from our app, it means A2A rejected the token before we even ran.

---

## D7: Why no CORS middleware in our SAP agent?

CORS (Cross-Origin Resource Sharing) is enforced by **browsers only**. When a browser makes a request to a different origin, the browser first asks the server for permission via a "preflight" OPTIONS request.

Our agent is called by **Joule** — a SAP backend service, not a browser. No browser = no CORS enforcement = no CORS middleware needed.

Add CORS only if a React frontend in a browser will call your FastAPI directly:
```python
# Only needed for browser → FastAPI calls
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000"])
```
