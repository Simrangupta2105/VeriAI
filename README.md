# VeriAI — Claim-Level AI Hallucination Detection & Verification Platform

[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-E92063.svg)](https://docs.pydantic.dev/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB.svg?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF.svg?logo=vite&logoColor=white)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**VeriAI** is a full-stack, claim-level **AI Hallucination Detection and Factual Verification System**. Rather than relying on brittle self-consistency loops or superficial keyword matching, VeriAI decomposes AI-generated text into atomic, typed propositions, evaluates each claim concurrently using an **independent Dual-LLM Parallel Consensus Engine**, detects fine-grained temporal, numerical, and relational contradictions, audits verdicts through an **Adversarial Critic**, and computes deterministic, explainable reliability and risk scores.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Technology Stack](#technology-stack)
3. [Multi-Agent Verification Pipeline](#multi-agent-verification-pipeline)
4. [Deterministic Scoring Model](#deterministic-scoring-model)
5. [Project Structure](#project-structure)
6. [Configuration & Environment Variables](#configuration--environment-variables)
7. [Quickstart & Usage](#quickstart--usage)
8. [REST API Reference](#rest-api-reference)
9. [Testing & Adversarial Benchmarking](#testing--adversarial-benchmarking)

---

## Architecture Overview

The primary analysis pipeline (`/api/analyze`) runs all extracted claims concurrently via `asyncio.gather` using Dual-LLM Parallel Consensus to prevent retriever poisoning, while preserving deterministic retrieval modules for isolated single-claim checks (`/api/verify`) and unit testing.

```text
USER INPUT (Question and/or Candidate Answer)
   │
   ▼
[1] ANSWER GENERATOR (backend/app/agents/generator.py)
    └─ Optional: synthesizes an initial answer if only a question is provided
   │
   ▼
[2] ATOMIC CLAIM EXTRACTOR (backend/app/agents/extractor.py)
    └─ Decomposes prose into atomic claims, assigns 1 of 14 types & importance (0.0–1.0)
   │
   ▼  (Concurrent execution via asyncio.gather per claim)
[3] DUAL-LLM PARALLEL CONSENSUS VERIFIER (backend/app/agents/verifier.py)
    ├─► Juror 1 (Fact Checker): Google Gemini (gemini-flash-lite-latest / gemini-3.5-flash-lite)
    ├─► Juror 2 (Fact Auditor): OpenAI GPT-4o-mini / Groq Llama-3.3-70B / Independent Gemini Auditor
    └─► Consensus Engine: Arithmetic rating averaging (0–100), conservative conflict resolution,
        and traceable EvidenceItem generation for UI inspection
   │
   ▼
[4] CONTRADICTION DETECTOR & ADVERSARIAL CRITIC (contradiction.py & critic.py)
    └─ Audits verdicts for temporal/numerical/entity collisions, weak provenance, and uncited claims
   │
   ▼
[5] HALLUCINATION SCORING ENGINE (backend/app/agents/scorer.py)
    └─ Computes deterministic Overall Reliability (0–100) & Hallucination Risk (%)
   │
   ▼
SQLITE AUDIT REPOSITORY (hallucination_verification.db)  ◄──►  REACT 19 FACT-DESK UI
```

---

## Technology Stack

Every component listed below is actively used in the VeriAI codebase:

| Layer | Technologies Used | Purpose in VeriAI |
| :--- | :--- | :--- |
| **Backend API & Runtime** | Python 3.11+, FastAPI (`>=0.110.0`), Uvicorn (`>=0.28.0`), Pydantic v2 (`>=2.6.0`) | Async REST API (`/api/*`), strict schema validation, OpenAPI docs (`/docs`), and production SPA serving |
| **HTTP & LLM Integration** | HTTPX (`>=0.27.0`), Requests (`>=2.31.0`), `python-dotenv` (`>=1.0.0`) | Non-blocking async requests, resilient synchronous HTTP POST fallback, and `.env` configuration |
| **AI / LLM Providers** | Google Gemini API, OpenAI API (`gpt-4o-mini`), Groq API (`llama-3.3-70b-versatile`) | Dual-LLM parallel fact-checking jurors, structured JSON claim extraction, and answer generation |
| **Isolated Retrieval (`/api/verify`)** | Wikipedia REST API, `duckduckgo-search` (`>=8.0.0`), BeautifulSoup4 (`>=4.12.0`) | On-demand encyclopedia/web lookup and HTML paragraph extraction for single-claim verification |
| **Database & Persistence** | SQLite3 (`hallucination_verification.db`) | Relational persistence for `reports`, `claims`, and `evidence` tables |
| **Frontend UI** | React 19, TypeScript, Vite 8, Tailwind CSS v3 | Interactive "Fact-Desk" dashboard with live stepper, gauges, proofread highlights, and JSON/text export |
| **Frontend State & Motion** | TanStack Query v5, React Router v7, Framer Motion, Lucide React, `oxlint` | API caching/mutations, client-side routing (`/`, `/check`, `/audits`, `/audits/:id`, `/about`), animations, and linting |
| **Testing & Reporting** | `pytest` (`>=8.0.0`), `pytest-asyncio` (`>=0.23.0`), ReportLab | Automated unit/integration tests, 10-case and 30-case benchmark harnesses, and PDF report generation |

---

## Multi-Agent Verification Pipeline

### 1. Answer Generator (`generator.py`)
- If a user supplies only a question without a candidate answer, synthesizes a baseline response using the configured LLM or deterministic fallback so the verification pipeline can audit it.

### 2. Atomic Claim Extractor (`extractor.py`)
- Splits compound paragraphs into discrete, non-overlapping factual propositions.
- Classifies each claim into **14 taxonomy types**: `historical`, `scientific`, `numerical`, `geographic`, `financial`, `political`, `technical`, `biographical`, `medical`, `temporal`, `opinion`, `definition`, `mathematical`, `other`.
- Assigns an `importance` weight (`0.0` to `1.0`) and sets `requires_verification = False` for subjective opinions (`NOT_FACTUAL`).

### 3. Dual-LLM Parallel Consensus Verifier (`verifier.py`)
- Eliminates fragile web scraping in the main `/api/analyze` pipeline to prevent retriever poisoning and false contradictions.
- Dispatches **Juror 1** (Google Gemini) and **Juror 2** (OpenAI `gpt-4o-mini`, Groq `llama-3.3-70b-versatile`, or an independent Gemini auditor) in parallel.
- Computes an arithmetic average rating (`0–100`) and applies conservative consensus arbitration across six verdict states:
  - `SUPPORTED`
  - `PARTIALLY_SUPPORTED`
  - `CONTRADICTED`
  - `UNVERIFIED`
  - `NOT_FACTUAL`
  - `VERIFICATION_UNAVAILABLE`
- Synthesizes traceable `EvidenceItem` records for each juror so every verdict is auditable in the UI.

### 4. Contradiction Detector & Adversarial Critic (`contradiction.py`, `critic.py`)
- **Contradiction Detector**: Scans for year/date mismatches, numerical divergences (`>10%`), capital city/office-holder discrepancies, and debunked myths.
- **Adversarial Critic**: Audits verifier outputs before scoring—overturning `SUPPORTED` to `CONTRADICTED` when discrepancies are caught, downgrading `SUPPORTED` to `PARTIALLY_SUPPORTED` when source quality is below `45.0` or absolute claims lack qualification, and revoking unsubstantiated verdicts without valid `evidence_id` citations.

### 5. Hallucination Scoring Engine (`scorer.py`)
- Aggregates claim-level verdicts into deterministic **Overall Reliability (`0–100`)** and **Hallucination Risk (`%`)** metrics with full per-claim breakdowns.

*(Note: `normalizer.py`, `retriever.py`, `evaluator.py`, and `backend/app/retrieval/*` support the standalone `POST /api/verify` endpoint and retrieval test suite.)*

---

## Deterministic Scoring Model

Scores are computed mathematically in [scorer.py](backend/app/agents/scorer.py):

1. **Effective Claim Weight**:
   $$w_i = \text{Importance}_i \times (0.5 + 0.5 \times \text{Confidence}_i)$$

2. **Verdict Score ($V_i$) & Risk Factor ($R_i$)** (using average source quality $SQ_i \in [0, 100]$):
   - `SUPPORTED`: $V_i = 1.0 \times \min(1.0, \max(0.6, SQ_i / 85.0))$, $R_i = 0.0$
   - `PARTIALLY_SUPPORTED`: $V_i = 0.65 \times \min(1.0, \max(0.6, SQ_i / 85.0))$, $R_i = 0.35$
   - `UNVERIFIED`: $V_i = 0.35$, $R_i = 0.50$
   - `CONTRADICTED`: $V_i = 0.0$, $R_i = 1.0$
   - `NOT_FACTUAL`: $V_i = 0.70$, $R_i = 0.10$
   - `VERIFICATION_UNAVAILABLE`: Excluded from weighted reliability and risk totals.

3. **Aggregation & Contradiction Penalty**:
   - $\text{Raw Reliability} = \frac{\sum w_i V_i}{\sum w_i} \times 100$, $\quad \text{Raw Risk} = \frac{\sum w_i R_i}{\sum w_i} \times 100$
   - For $K$ contradicted claims ($K > 0$), a severity penalty of $10.0 \times K$ is applied:
     $$\text{Overall Reliability} = \max(5.0, \text{Raw Reliability} - 10K), \quad \text{Hallucination Risk} = \min(98.0, \text{Raw Risk} + 10K)$$

---

## Project Structure

```text
VeriAI/
├── backend/
│   ├── app/
│   │   ├── agents/
│   │   │   ├── generator.py            # Answer Generator Agent
│   │   │   ├── extractor.py            # Atomic Claim Extractor & Classifier
│   │   │   ├── normalizer.py           # Query Planner & Entity Anchor Extractor
│   │   │   ├── retriever.py            # Evidence Retrieval Agent (/api/verify & tests)
│   │   │   ├── evaluator.py            # Source Quality Evaluator (0–100 domain rubric)
│   │   │   ├── verifier.py             # Dual-LLM Parallel Consensus & Grounded Verifier
│   │   │   ├── contradiction.py        # Temporal, Numerical & Relational Detector
│   │   │   ├── critic.py               # Adversarial Critic Auditor
│   │   │   └── scorer.py               # Deterministic Reliability & Risk Scoring Engine
│   │   ├── api/
│   │   │   ├── endpoints.py            # REST routers (/generate, /analyze, /claims, /verify, /reports)
│   │   │   └── health.py               # Service health & config status (/api/health)
│   │   ├── database/
│   │   │   ├── session.py              # SQLite schema & connection manager
│   │   │   └── repository.py           # Audit report CRUD operations
│   │   ├── models/
│   │   │   └── schemas.py              # Pydantic v2 models & enums
│   │   ├── retrieval/
│   │   │   ├── base.py                 # Abstract retriever interface
│   │   │   ├── wikipedia.py            # Wikipedia REST API client
│   │   │   ├── duckduckgo.py           # DuckDuckGo search client
│   │   │   └── scraper.py              # BeautifulSoup4 HTML cleaner & snippet extractor
│   │   ├── services/
│   │   │   ├── pipeline.py             # Async Dual-LLM PipelineOrchestrator
│   │   │   └── report_generator.py     # Plain-text audit trace formatter
│   │   ├── config.py                   # Environment settings loader
│   │   └── main.py                     # FastAPI app & React SPA static server
│   ├── evaluation/
│   │   ├── adversarial_cases.json      # 10-case adversarial benchmark dataset
│   │   ├── benchmark_30_cases.json     # 30-case extended benchmark dataset
│   │   ├── benchmark.py                # Evaluation harness (Precision/Recall/F1/ECE)
│   │   └── run_30_benchmark.py         # 30-case benchmark runner
│   └── tests/
│       ├── test_agents.py              # Extractor & agent unit tests
│       ├── test_api.py                 # FastAPI endpoint integration tests
│       ├── test_retrieval.py           # Scraper & retrieval unit tests
│       ├── test_scoring.py             # Mathematical scoring tests
│       └── test_verifier.py            # Grounding, contradiction & critic tests
├── frontend/
│   ├── src/
│   │   ├── components/                 # checker/, landing/, layout/, ui/
│   │   ├── hooks/                      # useVeriApi.ts (TanStack Query), useTheme.tsx
│   │   ├── lib/                        # api.ts, verdict.ts
│   │   ├── pages/                      # Landing, Checker, Audits, AuditDetail, About
│   │   └── types/                      # TypeScript API & UI interfaces
│   ├── dist/                           # Production Vite build served at /
│   ├── package.json                    # React 19, Vite 8, Tailwind CSS, Framer Motion
│   └── vite.config.ts                  # Vite bundler & /api proxy configuration
├── docs/                               # API Contract & Multi-API Architecture docs
├── .env.example                        # Environment variable template
├── hallucination_verification.db       # SQLite audit database
├── package.json                        # Root convenience npm scripts
├── pytest.ini                          # Pytest configuration
├── requirements.txt                    # Python dependencies
├── run.py                              # Unified CLI, test, benchmark & server launcher
└── start_app.bat                       # Windows one-click launcher
```

---

## Configuration & Environment Variables

Copy `.env.example` to `.env` and configure your preferred provider keys:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `HOST` | `0.0.0.0` | Server bind host |
| `PORT` | `8000` | Server bind port |
| `DEBUG` | `true` | Enable FastAPI/Uvicorn debug behavior |
| `DATABASE_URL` | `sqlite:///hallucination_verification.db` | SQLite database connection string |
| `GEMINI_API_KEY` / `GOOGLE_API_KEY` | `""` | Google Gemini API key (Juror 1 & claim extraction) |
| `OPENAI_API_KEY` | `""` | OpenAI API key (Juror 2 `gpt-4o-mini` auditor) |
| `GROQ_API_KEY` | `""` | Groq API key (Juror 2 `llama-3.3-70b-versatile` auditor) |
| `DEFAULT_MODEL` | `hybrid-verifier-v1` | Default model identifier reported by `/api/health` |
| `MAX_SEARCH_RESULTS` | `5` | Max results fetched per query in isolated retrieval mode |
| `REQUEST_TIMEOUT_SECONDS` | `15` | External HTTP request timeout |
| `ENABLE_CRITIC_PASS` | `true` | Enable/disable the Adversarial Critic audit pass |

---

## Quickstart & Usage

### 1. Install Backend Dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure Environment (Optional)
```bash
cp .env.example .env
```
Add your `GEMINI_API_KEY` (and optionally `OPENAI_API_KEY` or `GROQ_API_KEY`) to `.env` to enable live Dual-LLM parallel consensus. Without API keys, the system falls back to deterministic offline heuristics.

### 3. Build or Develop the Frontend
- **Development Server (Hot Reload on `http://localhost:5173`, proxies `/api/*` to port `8000`)**:
  ```bash
  cd frontend
  npm install
  npm run dev
  ```
- **Production Build**:
  ```bash
  cd frontend
  npm run build
  ```

### 4. Launch Unified Server & Dashboard
```bash
python run.py
```
*(Or double-click `start_app.bat` on Windows.)*

- **Dashboard UI**: `http://127.0.0.1:8000`
- **Interactive API Docs (Swagger)**: `http://127.0.0.1:8000/docs`
- **Health Check**: `http://127.0.0.1:8000/api/health`

---

## REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Returns service status, version, database path, critic flag, and LLM configuration state |
| `POST` | `/api/generate` | Generates an initial AI response for a given `question` |
| `POST` | `/api/claims` | Decomposes `answer` text into atomic, typed `Claim` objects |
| `POST` | `/api/verify` | Performs isolated retrieval + verification for a single `Claim` |
| `POST` | `/api/analyze` | Executes the full Dual-LLM verification pipeline, persists the report, and returns `VerificationReport` |
| `GET` | `/api/reports` | Lists recent verification audit summaries (`limit` query param: `1–100`) |
| `GET` | `/api/reports/{report_id}` | Retrieves a complete persisted `VerificationReport` by ID |
| `GET` | `/api/reports/{report_id}/text` | Exports a formatted plain-text audit transcript for a report |

---

## Testing & Adversarial Benchmarking

### Run Automated Test Suite
```bash
python run.py --test
# or: python -m pytest
```
Covers agent decomposition, scraper/retrieval logic, contradiction/critic checks, deterministic scoring math, and FastAPI endpoint integration.

### Run Adversarial Benchmark Suite
```bash
python run.py --benchmark
```
Evaluates verification accuracy, Precision, Recall, F1-Score, and Expected Calibration Error (ECE) across 10 core adversarial failure modes (false facts, incorrect dates, mixed true/fabricated claims, fake citations, conflicting attributions, outdated statistics, obscure facts, unit conversion errors, misleading context, and consensus fallacies).
