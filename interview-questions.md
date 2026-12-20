# Chapter 00 — Interview Questions: HTTP Fundamentals

> F01–F11: one-liner answers for exam/interview prep.
> Deep explanations: [basics.md](basics.md)

---

## F01: What is a Server?

**A server is a process that runs continuously, owns a port, and responds to incoming requests.**

Every FastAPI app = a server. Uvicorn is the runtime that keeps it alive and listening.

> One-liner: A server listens on a port 24/7, processes each request, and sends back a response.

---

## F02: What is a Client?

**A client is anything that initiates an HTTP request and reads the response — a browser, mobile app, another service, or curl.**

The same machine can be both. Our FastAPI agent is a *server* (for Joule) and a *client* (for SAP S4 OData).

> One-liner: A client sends requests and consumes responses — browser, React app, Postman, or another backend service.

---

## F03: What is HTTP?

**HTTP (HyperText Transfer Protocol) is the standard text-based protocol for client-server communication on the web.**

Every HTTP transaction has two parts: a **request** (client → server) and a **response** (server → client). Request contains: method + path + headers + optional body. Response contains: status code + headers + body.

> One-liner: HTTP is the rulebook — a request (method + path + headers + body) and a response (status code + headers + body).

---

## F04: What is the Request-Response cycle?

**Client sends request → server routes it → handler runs → response returned. Stateless — server remembers nothing between requests unless explicitly stored.**

```
Client ──► Uvicorn (parse HTTP) ──► Starlette (routing) ──► Pydantic (validate) ──► Your function ──► response
```

> One-liner: One complete round-trip — request in, handler runs, response out. Each request is independent.

---

## F05: What is a URL and an Endpoint?

**URL = full address (scheme + host + port + path + query string). Endpoint = a specific path + HTTP method the server handles.**

```
https://host:443/documents/42?company_code=1000
                 └── path ──┘  └── query params ──┘
```

> One-liner: URL is the address. Endpoint is path + method. `GET /documents/{id}` and `DELETE /documents/{id}` are two different endpoints on the same path.

---

## F06: What is an API?

**API (Application Programming Interface) is a published contract — defined endpoints with agreed request/response formats — that lets programs exchange data without knowing each other's internals.**

> One-liner: A set of endpoints with agreed schemas. The caller sends a request; the server returns data. Neither side needs to know the other's implementation.

---

## F07: What is JSON?

**JSON (JavaScript Object Notation) is the standard text format for exchanging data in REST APIs.**

Supports 6 types: string, number, boolean, null, array, object. Maps directly to Python dict/list.
FastAPI + Pydantic handle conversion automatically — no manual `json.loads()` / `json.dumps()` needed.

> One-liner: Lightweight text format for data exchange. Python dict/list = JSON object/array. FastAPI serializes automatically via Pydantic.

---

## F08: What are HTTP Methods?

**GET=Read, POST=Create, PUT=Replace, PATCH=Partial update, DELETE=Remove.**

| Method | Idempotent? | Has body? |
|---|---|---|
| GET | Yes | No |
| POST | No | Yes |
| PUT | Yes | Yes |
| PATCH | Yes | Yes |
| DELETE | Yes | No |

> One-liner: HTTP verbs that describe the action. URL identifies the resource; method identifies what to do with it.

---

## F09: What are HTTP Status Codes?

**Three-digit codes in every response: 2xx = success, 4xx = client error, 5xx = server bug.**

Key codes: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 422 Unprocessable Entity (Pydantic), 500 Internal Server Error.

> One-liner: 2xx success, 4xx your mistake, 5xx my bug. FastAPI returns 422 for Pydantic failures, 404 for missing routes, 500 for unhandled exceptions.

---

## F10: What is a good FastAPI project structure?

**Small app: `main.py` + `models.py`. Medium app: add `routers/`, `services/`, `db/`. Principle: routes thin, business logic in services.**

```
fastapi-demo/          ← small (tutorial)
├── main.py            ← app + all routes
├── models.py          ← Pydantic schemas
├── database.py        ← engine + get_db
└── database_models.py ← ORM table definitions
```

> One-liner: Separate HTTP handling (routes) from business logic (services) from data layer (DB). Start flat, split into routers/ as the app grows.

---

## F11: What is the typical data flow through a FastAPI service?

**Request → Pydantic validates input → route calls business logic → Pydantic serializes output → response.**

FastAPI handles the HTTP layer. Your code only sees clean Python objects.

ML course example: `Data Engineer → FastAPI → ML model → Prediction`
Our SAP example: `Joule → FastAPI Agent → SAP S4 + AI Core → FI analysis result`

> One-liner: HTTP in → validated Python objects → your logic (DB, ML, external API) → Python objects out → HTTP response. FastAPI manages both ends automatically.
