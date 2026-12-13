# Lejit AI — Legal Co-Pilot Backend

> Production AI backend for [Lejit AI](https://www.lejit.ai/) — an AI-powered legal automation platform serving lawyers, law firms, and law enforcement across India.

**Built by:** Anurag Pratap Singh (AI Intern)  
**Academic Reference:** Aryan's Thesis (`thesis/Aryan_Thesis.docx`)

---

## Architecture

![System Architecture](architecture.png)

---

## What This Does

A FastAPI service that combines LLMs, vector databases, OCR, and real-time transcription to automate legal workflows:

| Capability | What It Does |
|---|---|
| **RAG Legal Research** | Multi-strategy retrieval from Indian Kanoon case law with adaptive query classification |
| **Document Automation** | Wizard-based legal document drafting, template filling, chat-based editing, PDF/DOCX export |
| **IDP / OCR** | Smart text extraction — PyMuPDF → Google Vision → Gemini OCR fallback chain. Handwritten doc support |
| **Real-Time Stenography** | WebSocket speech-to-text with AWS Transcribe + Sarvam AI (12 Indic languages), voice commands in 15+ languages |
| **Case Comparison** | Multi-source document comparison with RAG-powered precedent retrieval |
| **Translation** | HTML-aware document translation preserving structure, 70+ languages |
| **Legal Arguments** | Court-ready IRAC Written Submissions with auto-cited precedents from RAG |
| **Kerala Courts** | Full integration with Kerala High Court digital system — search, details, proceedings, PDFs |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI (async Python) |
| LLMs | Google Gemini (2.5-flash, 3-flash-preview, 3.1-flash-lite-preview) |
| Embeddings | OpenAI `text-embedding-3-large` (1024-dim) |
| Vector DB | Milvus / Zilliz Cloud |
| Storage | AWS S3 |
| Database | MongoDB (Motor async driver) |
| OCR | Google Vision API + Gemini multimodal |
| Speech | AWS Transcribe + Sarvam AI |
| PDF | PyMuPDF, WeasyPrint, pdf2docx |
| Task Queue | Celery + Redis |

---

## Project Structure

```
├── lejit-ai/                       # Core FastAPI service
│   ├── app.py                      # Entry point — Milvus init, router registration
│   ├── routes/           (20 files) # API endpoints
│   ├── service/          (17 files) # Business logic
│   ├── prompts/           (6 files) # LLM prompt templates
│   ├── utils/             (9 files) # Helpers, OCR, transcription
│   ├── config/                     # Celery, DB config
│   ├── middleware/                 # Auth, rate limiting
│   ├── schema/                     # Pydantic models
│   ├── llm/                        # LLM abstraction
│   └── data-upload-milvus.py      # EU Court RAG indexer
│
├── drafts/                (38+ files) # Ops scripts — template upload, QA, scraping
├── thesis/                          # Academic thesis companion
└── README.md
```

---

## Setup

### Prerequisites

- Python 3.11+
- Redis (for Celery)
- Access to: Google Gemini API, OpenAI API, Milvus/Zilliz, AWS S3, MongoDB

### Install

```bash
cd lejit-ai
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Environment

Create `lejit-ai/env/.env`:

```env
# LLM
GEMINI_API_KEY=your-key
OPENAI_API_KEY=your-key

# Vector DB (Zilliz Cloud)
MILVUS_URI=https://your-instance.zillizcloud.com
MILVUS_TOKEN=your-token

# MongoDB
MONGO_URI=mongodb+srv://user:pass@cluster/dbname

# AWS
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_REGION=ap-south-1
S3_BUCKET_NAME=your-bucket

# Indian Kanoon
INDIAN_KANOON_API_KEY=your-key

# Transcription (optional)
SARVAM_API_KEY=your-key

# Backend
BASE_URL=https://api.lejit.ai
BACKEND_BASE_URL=https://api.lejit.ai/v2/backend

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Run

```bash
# API server
cd lejit-ai
uvicorn app:app --host 0.0.0.0 --port 8000 --reload

# Celery worker (separate terminal)
celery -A config.celery_app worker -Q document_processing --loglevel=info

# Celery monitor (optional)
celery -A config.celery_app flower
```

---

## Key Services Deep Dive

### RAG Engine (`service/indian_kanoon_rag.py`)
- Manages Milvus collection lifecycle (create → load → search → release)
- Three retrieval modes: **standard** (top_k=5), **comprehensive** (top_k=15 + LLM reranking), **full-document**
- Indian Kanoon API scraping → S3 storage → embedding → Milvus indexing

### Query Classifier (`service/query_classifier.py`)
- Hybrid keyword + LLM intent classification
- Routes queries to optimal retrieval strategy:
  - **Focused QnA** → standard search, low top_k
  - **Research** → comprehensive search, LLM reranking
  - **Summary** → full document retrieval
  - **Extraction** → map-reduce pipeline

### Document Processor (`service/document_processing_tasks.py`)
- Celery-backed background processing for large files
- **Parallel OCR + HTML generation** for handwritten PDFs — OCR pages stream into a queue while HTML generation starts concurrently
- Thread-safe chunk processing via `ThreadPoolExecutor`
- Email/SMS completion notifications

### Transcription (`routes/steno.py` + `utils/transcription.py`)
- WebSocket real-time speech-to-text
- Auto-routes: Indic languages → Sarvam AI, others → AWS Transcribe
- 20+ voice command types (punctuation, formatting, symbols) in 15+ languages
- Fuzzy matching via `rapidfuzz` for approximate voice command recognition

---

## API Endpoints (20 Route Files)

| Route | Path Prefix | Purpose |
|---|---|---|
| QnA | `/api/v2/legal/qna` | RAG-powered question answering |
| DocGen | `/api/v2/legal/docgen` | Document generation, export |
| Steno | `/api/v2/legal/steno` | WebSocket transcription |
| Case Comparison | `/api/v2/legal/compare` | Multi-source comparison |
| OCR/Translation | `/api/v2/legal/ocr` | Document scanning + translation |
| Lawyer Match | `/api/v2/legal/match` | AI lawyer suggestions |
| Background Upload | `/api/v2/legal/upload` | Async large doc processing |
| Kerala Courts | `/api/v2/legal/kerala` | Court search, details, PDFs |
| File Storage | `/api/v2/legal/files` | S3 file management |
| Legal Opinions | `/api/v2/legal/opinions` | Opinion session management |

---

## Template Management (`drafts/`)

38+ scripts for managing 1000+ legal document templates:

```bash
# Upload templates to dev
python drafts/uploadTemplate.py --country India --target dev

# Upload to production
python drafts/uploadTemplate.py --country India --target prod

# Dry run (check connections without uploading)
python drafts/uploadTemplate.py --dry-run

# Quality checks
python drafts/pdf_spelling_check.py          # Spelling QA
python drafts/find_duplicate_pdfs.py          # Dedup
python drafts/pdf_title_match_check.py        # Title verification
```

---

## Critical Patterns

### Async/Sync Bridge
All Milvus, Boto3, and PyMuPDF calls use `run_in_threadpool` to avoid blocking the async event loop. **Always maintain this pattern.**

### Multi-Tenant Support
JWT-based user type detection (`lawyer_citizen` vs `law_enforcement`) routes to different backend APIs with different field naming conventions.

### Graceful Degradation
```
OCR:     PyMuPDF → Google Vision → Gemini (fallback chain)
RAG:     Comprehensive → Standard (on failure)
Process: Parallel → Sequential (on error)
```

### New Indian Law Enforcement
All prompts enforce BNS/BNSS/BSA (2023) — the new criminal law framework. Old IPC/CrPC/Evidence Act references are auto-replaced.

---

## License

Proprietary — Lejit AI. Internal use only.
