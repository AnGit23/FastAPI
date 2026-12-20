# FastAPI Learning — Documentation Index

> Organized by chapter. Each folder contains **basics**, **doubts**, **interview questions**, and **diagrams** for that topic.
> Full flat reference files: [notes.md](../notes.md) · [interview_questions.md](../interview_questions.md)

---

## Folder Map

```
docs/
├── INDEX.md                        ← you are here
│
├── chapter-00-http-fundamentals/   ← Server, Client, HTTP, URL, API, JSON, Methods, Status Codes
│   ├── basics.md
│   ├── interview-questions.md      ← F01–F11
│   └── diagrams/
│       └── http-flow.html          ← interactive request-response animation
│
├── chapter-01-setup-and-first-app/ ← Installation, venv, uvicorn, first endpoint
│   ├── basics.md
│   ├── doubts.md                   ← python3, uv, venv scope, localhost, ports, Starlette, ASGI, --reload
│   └── diagrams/
│       ├── localhost-vs-cloud.html ← interactive: local vs cloud deployment
│       └── fastapi-full-flow.html  ← interactive: complete request pipeline with imports per stage
│
├── chapter-02-pydantic-and-models/ ← Pydantic BaseModel, models.py, validation
│   ├── basics.md
│   └── interview-questions.md      ← Q17 (Pydantic), Q04 (validation)
│
├── chapter-03-crud-in-memory/      ← GET/POST/PUT/PATCH/DELETE, path/query params
│   ├── basics.md
│   ├── doubts.md                   ← enumerate, del syntax, POST via browser, 200 vs 201
│   └── interview-questions.md      ← Q16 (params), Q08 (methods), Q09 (status codes)
│
├── chapter-04-swagger-and-testing/ ← /docs, /redoc, OpenAPI JSON, TestClient, status codes
│   ├── basics.md                   ← Swagger UI, ReDoc, openapi.json, TestClient, 201 vs 200
│   ├── doubts.md                   ← del crash, POST via browser, /document vs /documents, disable in prod
│   └── interview-questions.md      ← Swagger generation, ReDoc vs Swagger, TestClient, 201, route matching
│
├── chapter-05-advanced-fastapi/    ← async, middleware, auth, DI, APIRouter, BackgroundTasks
│   ├── basics.md
│   ├── doubts.md                   ← D1–D7 (from interview questions video)
│   └── interview-questions.md      ← Q02–Q15, Q18, Q20
│
├── chapter-07-to-11-database/      ← SQLAlchemy ORM, get_db, Depends, SQLite, .env
│   ├── basics.md
│   ├── doubts.md                   ← HANA URL, model_dump, path vs query params, SQLite limits
│   ├── interview-questions.md      ← Q03 (DB connections), Q11 (DI), Q19 (ORM)
│   └── diagrams/
│       └── server-architecture.html ← interactive: 3-tier architecture + server types
│
└── sap-agent-context/              ← SAP-specific: OData, HANA, auth, CORS for agents
    ├── basics.md
    └── diagrams/
        └── agent-auth-flow.html    ← interactive: IAS token → BTP Destination → S4
```

---

## Chapter Quick Reference

| Chapter | Topic | Key concepts | Interview Qs |
|---|---|---|---|
| [00](chapter-00-http-fundamentals/) | HTTP Fundamentals | Server, Client, HTTP, URL, API, JSON, Methods, Status Codes | F01–F11 |
| [01](chapter-01-setup-and-first-app/) | Setup & First App | venv, uvicorn, Starlette, ASGI, localhost, ports | Q01, Q07 |
| [02](chapter-02-pydantic-and-models/) | Pydantic & Models | BaseModel, Field, type coercion, 422 auto-response | Q17, Q04 |
| [03](chapter-03-crud-in-memory/) | CRUD In-Memory | GET/POST/PUT/PATCH/DELETE, path params, query params, Swagger | Q08, Q09, Q16 |
| [04](chapter-04-swagger-and-testing/) | Swagger & Testing | `/docs`, `/redoc`, `openapi.json`, TestClient, 201 vs 200, route matching | — |
| [05](chapter-05-advanced-fastapi/) | Advanced FastAPI | async def, middleware, OAuth2, DI, APIRouter, BackgroundTasks, lifespan | Q02–Q15, Q18, Q20 |
| [07–11](chapter-07-to-11-database/) | Database (SQLAlchemy) | ORM, `get_db`, `Depends`, SQLite, `.env`, model_dump | Q03, Q11, Q19 |
| [SAP](sap-agent-context/) | SAP & Agent Context | OData vs REST, HANA setup, BTP auth, CORS for agents | — |

---

## Content types in every chapter

| File | What it contains |
|---|---|
| `basics.md` | Key concepts for the chapter — tables, code examples, diagrams |
| `doubts.md` | Questions that came up during the tutorial — deep answers |
| `interview-questions.md` | Exam-ready Q&A for interview preparation |
| `diagrams/*.html` | Interactive HTML visualizations — open in browser |

---

## Related files (project root)

| File | Purpose |
|---|---|
| [../README.md](../README.md) | Project setup, daily workflow, full FAQ |
| [../notes.md](../notes.md) | Full flat reference — every doubt answered in one file (2900+ lines) |
| [../interview_questions.md](../interview_questions.md) | All interview Q&A in one file (Chapter 00 F01–F11 + Q01–Q20) |
| [../main.py](../main.py) | Current tutorial code |
| [../models.py](../models.py) | Pydantic models |
| [../database.py](../database.py) | SQLAlchemy engine + session factory |
| [../database_models.py](../database_models.py) | SQLAlchemy ORM models |
| [../examples/](../examples/) | Reference snapshots: in-memory and SQLite versions |
