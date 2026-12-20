# Chapter 00 — HTTP & API Fundamentals

> Prerequisites for every FastAPI concept. Understand these before writing a single route.
> Interactive request-response demo: [diagrams/http-flow.html](diagrams/http-flow.html)

---

## 1. Server vs Client

A **server** is a process that runs continuously, owns a port, and responds to requests.
A **client** is anything that sends a request and reads the response.

```
Client                    Server
  │  POST /documents       │
  │ ──────────────────────►│  (always listening)
  │                        │  parse → process → build response
  │◄────────────────────── │
  │  200 OK + JSON body    │
```

**The same machine can be both roles:**
- Our FastAPI agent = **server** (Joule calls it)
- Our FastAPI agent = **client** (it calls SAP S4 OData and SAP AI Core)

| Client type | Example in this project |
|---|---|
| Browser | Chrome loading Swagger UI |
| React frontend | Tutorial's `frontend/` folder |
| Another service | Joule calling our agent server-to-server |
| LangGraph tool | `S4Connector.get()` calling SAP OData |
| curl / Postman | Local testing tool |

---

## 2. What is HTTP?

**HTTP (HyperText Transfer Protocol)** — the text-based ruleset all clients and servers use to communicate. Every interaction is one **request → response** pair.

**Request anatomy:**
```
POST /documents HTTP/1.1          ← method + path + version
Host: localhost:8000              ← where to send it
Content-Type: application/json   ← what format the body is in
Authorization: Bearer eyJ...     ← optional auth header

{"document_number": "1900000001", "amount": 15000.0}   ← body (POST/PUT only)
```

**Response anatomy:**
```
HTTP/1.1 201 Created              ← version + status code + reason
Content-Type: application/json

{"id": 1, "document_number": "1900000001", "amount": 15000.0}   ← body
```

**HTTPS** = same protocol, TLS-encrypted transport. Structure identical.

---

## 3. URL and Endpoints

```
https://my-agent.cfapps.sap.hana.ondemand.com:443/documents/42?company_code=1000
│       │                                    │   │            │  └── query param
│       │                                    │   │            └── path param (id=42)
│       │                                    │   └── resource path
│       │                                    └── port
│       └── hostname
└── scheme
```

**Endpoint** = a specific path + HTTP method the server handles:
```python
GET  /documents       → list all
GET  /documents/{id}  → get one
POST /documents       → create
PUT  /documents/{id}  → replace
DELETE /documents/{id}→ remove
```

---

## 4. What is an API?

**API (Application Programming Interface)** — a published contract: defined endpoints with agreed request/response formats. The caller doesn't need to know the implementation.

```
Without API:  Your code → directly queries SAP database (needs ABAP access, VPN, schema knowledge)

With API:     Your code → POST /check-document {"doc": "1900000001"}
                       ← {"result": "consistent", "issues": []}
```

**Types used in SAP landscape:**

| Protocol | Format | Used by |
|---|---|---|
| REST (FastAPI) | JSON | Custom BTP extensions, our agent |
| OData v4 | JSON | SAP S4HANA, BTP services |
| OData v2 | XML or JSON | Legacy SAP (ECC, older S4) |
| SOAP | XML | Legacy enterprise, older SAP |

---

## 5. What is JSON?

```json
{
  "document_number": "1900000001",
  "company_code": "1000",
  "amount": 15000.00,
  "currency": "EUR",
  "is_reversed": false,
  "line_items": [
    {"line": 1, "amount": 10000.00},
    {"line": 2, "amount": 5000.00}
  ]
}
```

**JSON types → Python equivalents:**

| JSON | Example | Python |
|---|---|---|
| string | `"EUR"` | `str` |
| number | `15000.00` | `float` / `int` |
| boolean | `true` / `false` | `bool` |
| null | `null` | `None` |
| array | `[1, 2, 3]` | `list` |
| object | `{...}` | `dict` |

**FastAPI + Pydantic handle JSON automatically** — incoming JSON → Python object, outgoing Python object → JSON. No `json.loads()` / `json.dumps()` in your route handlers.

---

## 6. HTTP Methods

| Method | CRUD | Has body? | Idempotent? | FastAPI decorator |
|---|---|---|---|---|
| **GET** | Read | No | Yes | `@app.get()` |
| **POST** | Create | Yes | No | `@app.post()` |
| **PUT** | Replace | Yes | Yes | `@app.put()` |
| **PATCH** | Partial update | Yes | Yes | `@app.patch()` |
| **DELETE** | Remove | No | Yes | `@app.delete()` |

**Idempotent** = calling it N times has the same result as calling it once.
`DELETE /documents/1` — first call deletes it; second call finds nothing to delete — same end state.
`POST /documents` — each call creates a NEW document — not idempotent.

---

## 7. Status Codes

| Range | Category | Key codes |
|---|---|---|
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirect | 301 Moved, 302 Found |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 422 Unprocessable Entity |
| **5xx** | Server error | 500 Internal Server Error, 502 Bad Gateway |

**FastAPI auto-returns:**
- Route matched + success → **200** (override with `status_code=201` for POST)
- Pydantic validation fails → **422**
- No route for that URL → **404**
- Unhandled exception in your code → **500**

```python
from fastapi import HTTPException
raise HTTPException(status_code=404, detail="Document 42 not found")
# → HTTP 404  {"detail": "Document 42 not found"}
```

---

## 8. Request-Response cycle in FastAPI

```
Browser/Client
      │  GET /documents/1
      ▼
  Uvicorn                     ← ASGI server: TCP + HTTP parsing
      │  ASGI call
      ▼
  Starlette                   ← routing: matches GET /documents/{id}
      │  match → handler
      ▼
  FastAPI layer               ← Pydantic validates path param `id: int`
      │  calls function
      ▼
  Your route handler          ← your Python code runs
      │  return FIDocument(...)
      ▼
  Pydantic serializes         ← Python object → JSON bytes
      │
      ▼
  Uvicorn sends response bytes back
      │
      ▼
Browser/Client receives 200 OK + JSON
```

---

## 9. Project data flow (SAP agent context)

The ML course example: `Data Engineer → FastAPI → ML Model → Prediction`

Our equivalent: `Joule → FastAPI Agent → SAP S4 + AI Core → FI Analysis Result`

```
Joule (client)
  │  POST /agent/task + IAS bearer token
  ▼
FastAPI Agent (our code)
  ├── A2A framework validates IAS token
  ├── LangGraph agent runs:
  │   ├── GET /odata/ACDOCA  ──► SAP S4 OData
  │   └── LLM inference      ──► SAP AI Core
  ▼
Joule receives streamed tokens
```

**FastAPI's role in both cases:** handle HTTP protocol concerns (parsing, validation, auth headers, serialization) so your business logic only deals with clean Python objects.
