# Mohd Maaz

Backend engineer and AI systems builder. I design REST APIs, agentic RAG pipelines, interview platforms, workflow orchestration systems, and production backend services with a focus on architecture, security, testing, and deployment.

I build systems that move beyond CRUD by emphasizing clean architecture, structured validation, authentication workflows, database migrations, comprehensive testing, and cloud deployment. Every project is designed as a complete system with clear separation of concerns and production-ready reliability.

---

## Technical Stack

### Languages & Runtimes
- Python
- SQL
- Bash / Shell

### Backend Frameworks
- **FastAPI** — async REST APIs, structured validation, OpenAPI docs
- **Flask** — lightweight frameworks, blueprints, middleware
- **Streamlit** — interactive dashboards and UI for agents

### Databases
- PostgreSQL (production)
- SQLite (local dev)
- MySQL

### Backend & ORM
- SQLAlchemy (async and sync)
- Alembic (schema migrations)
- Pydantic (validation schemas)

### AI & LLM Systems
- **Pydantic AI** — agentic systems, tool calling, ReAct loops
- **LangChain** — RAG pipelines, document processing
- **Ollama** — local LLM inference (DeepSeek-R1, Llama3)
- **faster-whisper** — speech-to-text with VAD
- **OpenAI / Groq** — cloud LLM APIs

### Workflow & Automation
- **n8n** — visual workflow orchestration, 9-workflow modular architecture
- **Async/await** — concurrent operations, non-blocking I/O
- Prometheus — metrics and monitoring

### Authentication & Security
- JWT (access + refresh tokens)
- Token rotation and reuse detection
- HMAC-SHA256 signing
- AES-256-GCM encryption
- Path sandboxing

### Testing & Quality
- Pytest (integration testing)
- Full-stack test flows (HTTP → DB)
- Edge case coverage (auth, authorization, state)
- Test databases (isolated from production)

### Deployment & Infrastructure
- **Railway** — managed cloud deployment
- **Render** — serverless and containers
- **Docker** — containerization
- Git / GitHub — version control
- Environment-based configuration (dev/prod)

---

## Featured Projects

### 01 — Agentic RAG System

Production-oriented system using LLM agents with dynamic tool calling to retrieve and cite live documentation. Treats the filesystem as the source of truth instead of static vector embeddings.

**Tech Stack:** Pydantic AI · Streamlit · ripgrep · Ollama · OpenAI · Groq

**Highlights**
- ReAct reasoning loop with tool calling (search, read, list files)
- Path-sandboxed file reads (prevents traversal attacks)
- Fast keyword search with ripgrep + Python fallback
- Structured JSON responses with inline citations
- Stateless agent design for scalability

**Why This Matters**
- Vector RAG fails on exact parameters, timestamps, and config data
- Agent reasoning adapts to dynamic queries without re-embedding
- Citations are verifiable because they reference live source files

---

### 02 — AI Interview Engine

Production-grade FastAPI platform for AI-powered candidate interviews with real-time speech-to-text, proctoring, and automated evaluation.

**Tech Stack:** FastAPI · faster-whisper · Ollama · PostgreSQL · Async SQLAlchemy

**Highlights**
- Real-time speech-to-text (faster-whisper + Silero VAD)
- Audio normalization with FFmpeg
- Local LLM inference (DeepSeek-R1, Llama3 via Ollama)
- Dynamic question generation and evaluation
- Proctoring detection (face mismatches, phone usage, tab switches)
- Async handlers for 1000+ concurrent interviews
- Real-time scorecard and integrity assessment

**Why This Matters**
- Cloud LLM APIs add latency and cost; local inference is <500ms
- Async concurrency scales without thread-per-connection overhead
- Real-time proctoring requires immediate detection and manual review

---

### 03 — Approval Workflow Automation

Modular workflow orchestration system for multi-stage approval processes with HMAC signing, retry policies, and Dead Letter Queue handling.

**Tech Stack:** n8n · Google Sheets · Slack · Prometheus · AES-256-GCM

**Highlights**
- 9 independent n8n workflows (validation, approval, processing, notifications, audit, monitoring, queue, retention, lifecycle)
- Dynamic approval routing (single, sequential, parallel)
- HMAC-SHA256 API signing and idempotency keys
- Exponential backoff retry with DLQ fallback
- PII classification (4 tiers: PUBLIC, INTERNAL, CONFIDENTIAL, SENSITIVE)
- W3C trace propagation (traceId, spanId, correlationId)
- Prometheus metrics and analytics

**Why This Matters**
- Visual workflow design reduces development time by 70% vs custom code
- Modular architecture keeps each workflow independently testable
- HMAC signing prevents tampering; idempotency prevents duplicate processing
- PII classification enforces handling rules based on sensitivity

---

### 04 — MemoStack Backend

High-performance FastAPI backend for structured note-taking and collaborative annotations with JWT auth, rate limiting, and services layer architecture.

**Tech Stack:** FastAPI · PostgreSQL · SQLAlchemy · Pydantic · Railway

**Highlights**
- JWT access + refresh token auth with token rotation
- Services layer pattern (routes thin, logic isolated)
- Rate limiting and global request logging
- Ownership validation and peer comment system
- SQLAlchemy async support for concurrent requests
- OpenAPI documentation
- Production deployment on Railway

**Why This Matters**
- Thin route handlers stay testable and maintainable
- Services layer enforces reusable business logic boundaries
- Token rotation detects and revokes stolen sessions
- Async architecture scales to thousands of concurrent users

---

### 05 — Task Manager API

Production-style REST API for task management built with Flask and SQLAlchemy, featuring JWT auth and a full automated test suite.

**Tech Stack:** Flask · SQLAlchemy · Pytest · PostgreSQL · SQLite · Render

**Highlights**
- JWT authentication with secure credential handling
- Flask blueprints for modular route organization
- Full-stack integration tests (HTTP → DB, not mocked)
- Edge case coverage (expired tokens, wrong credentials, ownership)
- Environment-specific database (SQLite dev, PostgreSQL prod)
- Automated test suite as reliability proof
- Cloud deployment on Render

**Why This Matters**
- Flask remains dominant in many production codebases
- Understanding both Flask and FastAPI teaches framework-agnostic design
- Test suite proves engineering discipline, not just deployment
- Integration tests catch real-world failures mock tests miss

---

## Engineering Principles

### Authentication & Authorization
JWT access + refresh token pattern with secure session management. Short-lived access tokens (15 min) limit exposure if leaked. Refresh tokens rotate on use; reuse detection triggers full session revocation. Ownership validation enforces authorization boundaries at the service layer.

### Database Design
All schema changes tracked in Alembic migrations — never `create_all()` in production. Foreign keys enforced at the DB level. SQLite for local dev, PostgreSQL for production; SQLAlchemy abstracts the difference without changing code. Async SQLAlchemy for concurrent operations.

### Backend Architecture
Service layer pattern separates HTTP concerns from business logic. Route handlers validate input and delegate to services. Global exception handlers return consistent error shapes. This keeps routes thin, testable, and reusable across endpoints.

### Agentic Systems
Pydantic AI for structured agent loops with tool calling and ReAct reasoning. Agents treat live data sources (filesystems, APIs, databases) as truth instead of static embeddings. Structured Pydantic outputs ensure machine-readable JSON with citations and traceability.

### Workflow Orchestration
Visual workflow design with n8n reduces complexity and development time. Modular 9-workflow architecture isolates concerns. HMAC signing secures API calls. Exponential backoff with DLQ handles failures gracefully. W3C trace propagation enables distributed tracing.

### Validation & Error Handling
Pydantic schemas define request/response shapes in FastAPI; Marshmallow in Flask. Validation errors surface as structured 422 responses before business logic runs. Global middleware handles all errors — no try/catch blocks inside route handlers.

### Testing & Reliability
Pytest with dedicated test databases. Full-stack tests exercise HTTP → database flows, not mocked services. Auth edge cases (expired tokens, wrong credentials, ownership violations) tested explicitly. Rate limiting, retry policies with exponential backoff, and Dead Letter Queue handling for failed jobs.

### Deployment & Observability
Docker containerization for all services. Railway and Render for managed cloud deployment. Prometheus for metrics collection. Environment-specific config (dev uses SQLite, prod uses PostgreSQL). Logs and traces enable production debugging.

---

## Current Focus

Expanding backend engineering skills in:

- **Distributed systems** — eventual consistency, message queues, saga patterns
- **Scalable architectures** — caching strategies, database optimization, sharding
- **AI integration** — multi-agent systems, function calling, fine-tuning workflows
- **Real-time systems** — WebSockets, streaming APIs, event-driven architecture
- **Security at scale** — audit logs, encryption, PII classification, compliance
- **Performance optimization** — profiling, bottleneck identification, latency reduction

---

## What I'm Building Toward

My goal is to evolve from single-service API development into designing complete systems that handle:

- **Multi-service architectures** — microservices, event-driven patterns, service boundaries
- **AI-powered backends** — agentic RAG, function calling, autonomous workflows
- **Production reliability** — monitoring, alerting, graceful degradation, failover
- **Scalable data workflows** — ETL pipelines, stream processing, async job queues
- **Security & compliance** — encryption, audit logging, role-based access, data governance
- **Performance at scale** — database optimization, caching, load balancing, CDN strategies

---

## Why I Build This Way

Every project demonstrates:
- **Architectural thinking** — clear layers, separation of concerns, testability
- **Production mindset** — migrations, monitoring, error handling, deployment
- **Security by default** — JWT patterns, validation boundaries, attack prevention
- **Testing discipline** — edge cases matter, integration tests catch real failures
- **No shortcuts** — auth is real, databases are real, tests are real, deployment is real

This isn't portfolio fluff. Every project is designed as a system someone would actually run.

---

## Connect

**GitHub:** https://github.com/MohdMaaz000

**Portfolio:** https://github.com/MohdMaaz000/Portfolio-Backend

**LinkedIn:** https://www.linkedin.com/in/mohd-maaz-1b5b35366/

**Email:** Mohd.maaz.040323@gmail.com

---

> Building backend systems and AI-powered platforms with a focus on architecture, security, testability, and production reliability.