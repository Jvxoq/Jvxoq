# Jason Daniel B

**AI Engineer — Agent Systems + Production Backends**

I ship agent systems end-to-end. LangGraph for orchestration, FastAPI backends for everything around it — auth, state, retrieval, streaming. Backends are not an afterthought, they are what makes the agent reliable.

`FastAPI (async)` · `LangGraph` · `PostgreSQL + Alembic` · `Qdrant` · `Redis` · `SSE streaming` · `Docker` · `GitHub Actions`

---

### AlignAI — EU AI Act compliance auditor

**[Live demo](https://alignai-eight.vercel.app)** · **[Code](https://github.com/Jvxoq/alignai)**

Describe a product feature in plain English, get back a structured compliance report grounded in the actual regulation. Every finding cites the article it came from.

Three deployed services: **LangGraph agent** (Groq, Gemini embeddings, Qdrant, Redis) + **async FastAPI backend** (PostgreSQL, JWT, Alembic) + **React frontend** (SSE streaming). Backend proxies to agent over HTTP (`langgraph-sdk`), no shared imports. Separate CI per service.

---

### Talk to the Web — RAG chat with voice

**[Live demo](https://talk-to-web.vercel.app)** · **[Code](https://github.com/Jvxoq/talk-to-web)**

Upload a PDF/DOCX/text file, then chat about it. The agent can retrieve your documents (Qdrant), fetch a web page, or search the web (Tavily) — plus live speech-to-text (Deepgram).

Backend is an **onion-architecture reference** (`domain → application → adapters/api`), mechanically enforced by `lint-imports`. One place wires everything (`composition.py`). `Postgres` for chat state, `Qdrant` for vectors, `Alembic` for migrations, `SSE` for streaming. See [`ARCHITECTURE.md`](https://github.com/Jvxoq/talk-to-web/blob/main/ARCHITECTURE.md).

---

### LLMWatch — self-repairing price feed for AI model APIs

**[Code](https://github.com/Jvxoq/llmwatch)**

A small infra tool you can run to pick the right model without getting burned by a stale price. Scrapes provider pricing, validates it, self-repairs when a page changes.

`Python` · `scraping + validation` · `scheduled checks`

---

### Other agents

- **[research-agent](https://github.com/Jvxoq/research-agent)** — multi-step research agent: `generate queries → parallel web research → reflection → synthesize`. LangGraph `Send` for concurrency, structured output between nodes.

---

### Stack — backend first

**Backend:** Python · FastAPI (async) · SQLAlchemy · Alembic · PostgreSQL · JWT (access + refresh) · SSE / WebSocket · Pydantic
**Agent:** LangGraph · LangChain · RAG · Groq · Gemini (embeddings) · Tavily
**Infra:** Qdrant · Redis · Docker · GitHub Actions · Vercel / Render · Neon

---

Open to **Applied AI / AI Engineering** roles — remote, US or EU. Based in Tamil Nadu, India (IST, UTC+5:30) — overlap with US mornings / EU days.

[LinkedIn](https://www.linkedin.com/in/jason-daniel-b-148b83216/) · [winjasdan2@gmail.com](mailto:winjasdan2@gmail.com)
