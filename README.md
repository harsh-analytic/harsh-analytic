# Hi, I'm Harsh — Software Engineer building production-grade AI systems

Electrical Engineering graduate from **Delhi Technological University (DTU, '26)** focused on **Python · FastAPI · React/TypeScript · PostgreSQL**. I build and ship full-stack software end-to-end—from async APIs and hybrid search to tested UIs and live cloud deployments.

---

### Flagship Project — [NEXUS](https://github.com/harsh-analytic/nexus-ai)

**Owner-scoped grounded document Q&A platform** (FastAPI · PostgreSQL/pgvector · React 19 · TypeScript · Docker · Groq/Ollama)  
**[Live App](https://nexus-ai-sage-nu.vercel.app)** · **[API Docs](https://nexus-api-1f8v.onrender.com/docs)** · **[Source Code](https://github.com/harsh-analytic/nexus-ai)** · **[Demo Video](https://github.com/harsh-analytic/nexus-ai/blob/main/docs/demo/nexus-demo.webm)**

- **Hybrid RRF retrieval:** fuses 384-d `pgvector` cosine distance (`BAAI/bge-small-en-v1.5`) with PostgreSQL `tsvector`/GIN full-text search — **100% Hit@3/Hit@5**, **0.950 MRR@5** (vs `0.942` semantic-only) on a 28-question ops benchmark.
- **3-layer abstention & citation integrity:** pre-generation relevance gate (`0.0 ms` generation on out-of-scope queries), strict JSON validation, and chunk-ID verification — **8/8 unanswerable refusals**, **100% citation presence** among answered queries.
- **Verified live in production:** `687.14 ms` Groq generation (`openai/gpt-oss-120b`) on Render + Vercel with **0 console errors** in headless Playwright E2E checks.
- **Engineering hygiene:** 66 passing pytest tests, 11/11 API smoke suite, non-root Docker Compose stack, Alembic migrations, and configurable CORS/security headers.

[![NEXUS grounded answer with clickable inline citation and SourceDrawer](https://raw.githubusercontent.com/harsh-analytic/nexus-ai/main/docs/demo/ask-citation.png)](https://nexus-ai-sage-nu.vercel.app)

---

### Tech Stack

- **Languages:** Python, TypeScript, JavaScript, SQL, C++
- **Backend & Data:** FastAPI, REST APIs, SQLAlchemy (async), Alembic, Pydantic, PostgreSQL, `pgvector`, full-text search, JWT auth
- **Frontend:** React, Vite, Tailwind CSS
- **AI / LLM:** RAG, hybrid search (RRF), embeddings (FastEmbed), Groq / Ollama / Gemini APIs, evaluation harnesses
- **Testing & DevOps:** pytest, Playwright, Docker, Docker Compose, nginx, Render, Vercel, Git/GitHub, Linux (WSL)

---

### Also Built (Data & SQL Foundations)

| Repository | What It Demonstrates |
| --- | --- |
| [olist-ecommerce-business-analytics](https://github.com/harsh-analytic/olist-ecommerce-business-analytics) | PostgreSQL joins, CTEs, and window functions across 9 datasets (99,440 orders, 93,395 customers) + Power BI DAX |
| [Retail-Executive-Performance-Dashboard](https://github.com/harsh-analytic/Retail-Executive-Performance-Dashboard) | Interactive Power BI executive dashboard (DAX, Power Query) covering sales, profitability, and regional KPIs |
| [Airline-Passenger-Demand-Analysis](https://github.com/harsh-analytic/Airline-Passenger-Demand-Analysis) | Aviation demand and traffic trend analytics built in Power BI |

---

### Research

**Unmasking Stealth Attacks: A Machine Learning-Based Approach to False Data Injection Detection** (DTU EE Capstone, May 2026) — Submitted to **IEEE SEGE 2026** (Paper ID `SG044`). Four-class detection on a 20,000-sample IEEE 14-bus dataset comparing KNN, SVM, Random Forest, XGBoost, and a Residual MLP with nested cross-validation and an 85-dimensional feature vector.

---

### Connect

- **LinkedIn:** [linkedin.com/in/harsh-analytic](https://www.linkedin.com/in/harsh-analytic/)
- **Email:** [harsh.solver@gmail.com](mailto:harsh.solver@gmail.com)
- **Live Demo:** [nexus-ai-sage-nu.vercel.app](https://nexus-ai-sage-nu.vercel.app)
