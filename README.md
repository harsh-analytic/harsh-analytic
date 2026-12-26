# Hi, I'm Harsh — Software Engineer building production-grade AI systems

Electrical Engineering graduate from **Delhi Technological University (DTU, '26)** focused on **Python · FastAPI · React/TypeScript · PostgreSQL**. I build and ship full-stack software and stateful AI systems end-to-end—from async APIs, hybrid search, and **LangGraph** workflows to tested UIs, CI/CD, and cloud deployments.

---

### Flagship Projects

#### 1. [NEXUS — Grounded Document Q&A Platform (RAG)](https://github.com/harsh-analytic/nexus-ai)
**FastAPI · PostgreSQL/pgvector · React 19 · TypeScript · Docker · Groq/Ollama**  
**[Live App](https://nexus-ai-sage-nu.vercel.app)** · **[API Docs](https://nexus-api-1f8v.onrender.com/docs)** · **[Source](https://github.com/harsh-analytic/nexus-ai)** · **[Demo Video](https://github.com/harsh-analytic/nexus-ai/blob/main/docs/demo/nexus-demo.webm)**

- **Hybrid RRF retrieval:** fuses 384-d `pgvector` cosine distance (`BAAI/bge-small-en-v1.5`) with PostgreSQL `tsvector`/GIN full-text search — **100% Hit@3/Hit@5**, **0.950 MRR@5** (vs `0.942` semantic-only) on a 28-question benchmark.
- **3-layer abstention & citation integrity:** pre-generation relevance gate (`0.0 ms` generation on out-of-scope queries), strict JSON schema, and chunk-ID verification — **8/8 refusals**, **100% citation presence** among answered queries.
- **Verified live:** `687.14 ms` Groq generation (`openai/gpt-oss-120b`) on Render + Vercel, **66 passing pytest tests**, **11/11 smoke tests**, Playwright E2E (**0 console errors**).

#### 2. [OpsPilot — Autonomous Incident & PR Triage Agent (LangGraph)](https://github.com/harsh-analytic/opspilot-ai)
**LangGraph · FastAPI · PostgreSQL (`SKIP LOCKED` + Checkpointer) · SSE · React/TypeScript · Docker · GitHub Actions CI**  
**[Source](https://github.com/harsh-analytic/opspilot-ai)** · **[Demo Video](https://github.com/harsh-analytic/opspilot-ai/blob/main/docs/demo/opspilot-demo.webm)**

- **Stateful multi-step LangGraph workflow:** 7-node `StateGraph` (`ingest → classify → gather_context → propose_plan → approval_gate → execute_action → postmortem`) with conditional routing and durable **`AsyncPostgresSaver`** checkpointing.
- **True Human-in-the-Loop (HITL):** pauses risky write actions with LangGraph `interrupt()` and resumes the exact persisted thread via `Command(resume=...)` after Approve/Reject (auto-approves `sev3` read-only alerts).
- **Production reliability & observability:** HMAC-SHA256 webhooks with idempotency keys, PostgreSQL **`FOR UPDATE SKIP LOCKED`** async queue with backoff retries/dead-letter, live **SSE** streaming, per-node token/cost/latency tracing, **7/7 pytest tests**, and **green GitHub Actions CI**.

| NEXUS (Grounded RAG) | OpsPilot (LangGraph Agent + HITL) |
| --- | --- |
| [![NEXUS grounded answer](https://raw.githubusercontent.com/harsh-analytic/nexus-ai/main/docs/demo/ask-citation.png)](https://nexus-ai-sage-nu.vercel.app) | [![OpsPilot HITL Approval Gate](https://raw.githubusercontent.com/harsh-analytic/opspilot-ai/main/docs/demo/hitl-approval.png)](https://github.com/harsh-analytic/opspilot-ai) |

---

### Tech Stack

- **Languages:** Python, TypeScript, JavaScript, SQL, C++
- **Backend & Async:** FastAPI, REST APIs, SQLAlchemy (async), Alembic, Pydantic, PostgreSQL, `pgvector`, `SKIP LOCKED` queues, SSE, Webhooks (HMAC-SHA256), JWT
- **AI / Agents:** **LangGraph** (StateGraph, HITL `interrupt`, Postgres checkpointing), RAG, hybrid search (RRF), FastEmbed, Groq / Ollama / Gemini APIs, LLM evaluation
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS
- **Testing & DevOps:** pytest, Playwright E2E, GitHub Actions CI, Docker, Docker Compose, nginx, Render, Vercel, Linux (WSL)

---

### Also Built (Data & SQL Foundations)

| Repository | What It Demonstrates |
| --- | --- |
| [olist-ecommerce-business-analytics](https://github.com/harsh-analytic/olist-ecommerce-business-analytics) | PostgreSQL joins, CTEs, and window functions across 9 datasets (99,440 orders, 93,395 customers) + Power BI DAX |
| [Retail-Executive-Performance-Dashboard](https://github.com/harsh-analytic/Retail-Executive-Performance-Dashboard) | Interactive Power BI executive dashboard (DAX, Power Query) covering sales, profitability, and regional KPIs |
| [Airline-Passenger-Demand-Analysis](https://github.com/harsh-analytic/Airline-Passenger-Demand-Analysis) | Aviation demand and traffic trend analytics built in Power BI (439M passengers, 77 airlines) |

---

### Research

**Unmasking Stealth Attacks: A Machine Learning-Based Approach to False Data Injection Detection** (DTU EE Capstone, May 2026) — Submitted to **IEEE SEGE 2026** (Paper ID `SG044`). Four-class detection on a 20,000-sample IEEE 14-bus dataset comparing KNN, SVM, Random Forest, XGBoost, and a Residual MLP with nested cross-validation and an 85-dimensional feature vector.

---

### Connect

- **LinkedIn:** [linkedin.com/in/harsh-analytic](https://www.linkedin.com/in/harsh-analytic/)
- **Email:** [harsh.solver@gmail.com](mailto:harsh.solver@gmail.com)
- **Live Demo (NEXUS):** [nexus-ai-sage-nu.vercel.app](https://nexus-ai-sage-nu.vercel.app)
