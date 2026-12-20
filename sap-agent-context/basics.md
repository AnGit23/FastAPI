# SAP Agent Context — Basics

> How FastAPI concepts map to our `my_finance_agent` PoC.
> Diagrams: [diagrams/agent-auth-flow.html](diagrams/agent-auth-flow.html)

---

## Why SAP uses OData instead of FastAPI

**OData is a protocol standard. FastAPI is a Python framework. They are not alternatives.**

| | OData | FastAPI |
|---|---|---|
| Type | Protocol standard (like REST + extra conventions) | Python web framework |
| Created by | SAP + Microsoft → standardized by OASIS | Sebastián Ramírez (tiangolo) |
| Runs on | ABAP runtime (S4), Java runtime (BTP) | Python 3.8+ |
| Gives you | `$filter`, `$expand`, `$metadata`, auto-schema | Routes, Pydantic validation, Swagger docs |
| SAP uses it for | Core ERP APIs (Materials, FI Documents, Vendors) | Custom extensions on BTP |

SAP S4 HANA exposes thousands of OData services because:
1. SAP's core is ABAP/Java, not Python
2. OData provides standardized discovery (`$metadata`) that SAP Fiori uses to auto-generate UIs
3. The OData standard was co-defined by SAP — it's built into the ABAP runtime

**SAP DOES use FastAPI** — for custom Python extensions on BTP. Our `my_finance_agent` is a FastAPI service running on BTP Cloud Foundry. It calls S4 OData endpoints.

---

## Three auth layers in our SAP agent

```
Joule (browser or SAP BTP service)
  │
  │  Authorization: Bearer <SAP IAS JWT>
  ▼
A2A Framework (BTP layer, not our code)
  │  Validates IAS JWT: signature, expiry, tenant, scope
  │  Passes verified identity to our app
  ▼
Our FastAPI app
  │
  ├──► SAP S4 OData (via BTP Destination Service)
  │    HTTP header: X-destination-name: FI_EXT_S4
  │    BTP injects credentials transparently
  │
  └──► SAP AI Core (via service binding)
       ChatLiteLLM reads env vars set by BTP at deploy time
```

**We write zero auth code.** Each layer is handled by the platform:
- Layer 1: A2A validates the caller's SAP IAS token
- Layer 2: BTP Destination Service injects S4 credentials
- Layer 3: AI Core service binding provides LLM credentials

---

## CORSMiddleware — why we don't need it

CORS (Cross-Origin Resource Sharing) is enforced by **browsers only**. The browser checks whether the server allows cross-origin requests before forwarding them.

Our agent's callers:
- **Joule** — SAP backend service (not a browser)
- **BTP services** — server-to-server calls

No browser = no CORS enforcement = no `CORSMiddleware` needed.

If a React frontend ever calls our agent directly from a browser, add:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-fiori-launchpad.com"],
    allow_methods=["POST"],
)
```

---

## Our agent's FastAPI structure

```python
# main.py
from fastapi import FastAPI
from contextlib import asynccontextmanager
from agent import FICheckAgent

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.agent = FICheckAgent()   # init once at startup
    yield
    # cleanup if needed

app = FastAPI(lifespan=lifespan)

# models.py — Pydantic schemas
class FICheckRequest(BaseModel):
    company_code: str
    posting_date: str
    query: Optional[str] = None

class FICheckResponse(BaseModel):
    status: str
    result: str

# route
@app.post("/fi-check")
async def run_fi_check(request: FICheckRequest):
    agent = app.state.agent
    result = await agent.run(request.company_code, request.posting_date)
    return FICheckResponse(status="ok", result=result)
```

Pattern is identical to the tutorial — the difference is in `agent.run()`, which calls SAP S4 + AI Core instead of querying SQLite.

---

## What would change to use HANA as the database?

Currently our agent uses `MemorySaver` (in-RAM LangGraph state) and `AgentMemoryClient` (HANA via its own pooling). If we ever move to SQLAlchemy for direct HANA access:

```python
# 1. Install
# pip install sqlalchemy-hana hdbcli

# 2. database.py — only these lines change
DATABASE_URL = "hana+hdbcli://DBADMIN:pass@host:443/SCHEMA"
engine = create_engine(DATABASE_URL)
# No check_same_thread needed for HANA

# 3. database_models.py — column types for SAP data
from sqlalchemy import Numeric, String

class FIDocumentDB(Base):
    __tablename__ = "fi_documents"
    document_number = Column(String(10))
    amount = Column(Numeric(23, 2))      # SAP fixed-precision decimal
    posting_date = Column(String(8))     # SAP YYYYMMDD date format
    company_code = Column(String(4))     # SAP 4-char company code
```

All routes, Pydantic models, and `Depends(get_db)` patterns stay identical.

---

## LangGraph agent as a FastAPI service — the full picture

```
Joule / external caller
      │  POST /fi-check  {"company_code": "1000", "posting_date": "2024-01-15"}
      ▼
  FastAPI (Pydantic validates → FICheckRequest object)
      │
      ▼
  LangGraph agent.invoke(state)
      │
      ├──► S4 OData tool (async httpx → GET FI documents)
      │    Result: list of open items, GR/IR matches
      │
      ├──► AI Core LLM (ChatLiteLLM → Claude/GPT-4)
      │    Input: FI data + system prompt
      │    Output: analysis text
      │
      └──► MemorySaver (in-RAM state between turns)
           Stores: conversation history, intermediate results
      │
      ▼
  FastAPI (Pydantic serializes → FICheckResponse JSON)
      │
      ▼
Joule renders analysis to user
```

This is "FastAPI + ML Model flow" from the fundamentals chapter, applied to our SAP PoC.
