# BookIQ — Agentic RAG Book Discovery & Management System

**Full-stack AI-powered book library and retrieval platform built with Django REST Framework, React, ChromaDB, LangGraph, and Groq.**

[GitHub Repository](https://github.com/Aritrraa/BookIq)

---

## Problem Statement

Traditional catalog search relies on keyword matching and misses thematic or comparative reader queries. Single-pass RAG pipelines also fail when vector retrieval returns sparse or low-relevance chunks without fallback or grounding checks.

---

## Implementation Status (Public GitHub vs. Local Workspace)

| Feature | Status | Evidence |
| :--- | :--- | :--- |
| **Django 4.2 + DRF Book CRUD, Stats & Caching** | `IMPLEMENTED AND VERIFIED` *(Public `main`)* | `backend/books/models.py`, `views.py`, `serializers.py`, `urls.py` |
| **3-Tier Smart Chunking + ChromaDB + `all-MiniLM-L6-v2`** | `IMPLEMENTED AND VERIFIED` *(Public `main`)* | `backend/books/ai_service.py` (`smart_chunk`, `store_book_embeddings`, `similarity_search`) |
| **5-Node LangGraph RAG (`classify -> search -> evaluate -> enrich/generate`)** | `IMPLEMENTED AND VERIFIED` *(Public `main`)* | `backend/books/agent.py` @ `245b09f1` |
| **Automated Book Scraping (`requests` + `BeautifulSoup4` / optional Selenium)** | `IMPLEMENTED BUT NOT FULLY VERIFIED` *(Public `main`)* | `backend/books/scraper.py` (network scraper not run live during audit) |
| **Auth Endpoints (`/api/auth/register/`, `/login/`, `/me/`)** | `IMPLEMENTED BUT NOT FULLY VERIFIED` *(Public `main`)* | `backend/books/views.py`, `middleware.py` |
| **Corrective RAG (`critique` node + query reformulation retry)** | `LOCAL-ONLY IMPLEMENTATION` | `C:\Users\KIIT\Desktop\bookiq\backend\books\agent.py` (`evaluate_answer`, `should_retry`; uncommitted) |
| **SQLite GraphRAG (`GraphEntity`, `GraphRelationship`) & `RAGQueryLog`** | `LOCAL-ONLY IMPLEMENTATION` | `C:\Users\KIIT\Desktop\bookiq\backend\books\migrations\0003_*.py`, `0004_*.py`, `ObservabilityPage.jsx` (uncommitted) |
| **API Automated Tests (`backend/books/tests/test_api.py`)** | `IMPLEMENTED BUT NOT FULLY VERIFIED` *(Local workspace)* | `C:\Users\KIIT\Desktop\bookiq\backend\books\tests\test_api.py` (`Ran 3 tests in 69.133s — OK`, fallback path used because local `GROQ_API_KEY` returned `401 Invalid API Key`; `0` tests on GitHub `main`) |

---

## System Architecture

### Public GitHub (`main` @ `245b09f1`)
```mermaid
flowchart LR
    UI[React 18 + Vite\nDashboard / Library / Ask] -->|Axios REST| API[Django 4.2 + DRF\n/api/books/ask/]
    API --> C[classify\nGroq llama-3.3-70b-versatile]
    C --> S[search\nChromaDB + all-MiniLM-L6-v2]
    S --> E[evaluate\nscore >= 0.15]
    E -->|chunks found| G[generate\nGroq Answer + Citations]
    E -->|no good chunks| EN[enrich\nSQLite Book Metadata]
    EN --> G
    G --> UI
```

### Local Uncommitted Extension (`C:\Users\KIIT\Desktop\bookiq`)
Adds `critique` (`evaluate_answer`) after `generate`/`enrich` with a conditional `should_retry` loop back to `search` (max 1 retry), plus SQLite `GraphEntity`/`GraphRelationship` lookup and `ObservabilityPage.jsx`.

---

## Technology Stack

- **Backend (`backend/requirements.txt`):** Python, Django `4.2.9`, `djangorestframework==3.14.0`, `django-cors-headers==4.3.1`, `python-dotenv==1.0.0`, SQLite
- **AI / RAG:** `langgraph>=1.1.0`, `langchain-core>=1.3.0`, `groq==0.5.0` (`llama-3.3-70b-versatile`), `openai==1.30.1`, `chromadb==0.4.22`, `sentence-transformers==2.5.1` (`all-MiniLM-L6-v2`)
- **Scraping:** `requests==2.31.0`, `beautifulsoup4==4.12.3`, `selenium==4.18.1`, `webdriver-manager==4.0.1`
- **Frontend (`frontend/package.json`):** React `18.3.1`, Vite `5.4.2`, `axios`, `react-router-dom`, `react-markdown`, Tailwind CSS + Vanilla CSS

---

## API Endpoints (`backend/books/urls.py`)

### Public `main`
- `GET / POST /api/books/` · `GET /api/books/<id>/` · `GET /api/books/<id>/recommendations/`
- `POST /api/books/ask/`
- `POST / GET /api/scrape/` · `GET /api/stats/` · `GET /api/genres/`
- `POST /api/auth/register/` · `POST /api/auth/login/` · `GET / PUT /api/auth/me/`

### Local Uncommitted Additions
- `POST /api/books/analyze-cover/` · `POST /api/books/<id>/generate-insights/` · `POST /api/books/generate-missing-insights/`
- `GET /api/observability/logs/` · `GET /api/observability/stats/`

---

## Installation & Setup

### 1. Backend
```bash
git clone https://github.com/Aritrraa/BookIq.git
cd BookIq/backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Configure `backend/.env` (never commit `.env`):
```env
GROQ_API_KEY=your_groq_api_key_here
DJANGO_SECRET_KEY=replace-with-random-secret-key
DEBUG=True
```

Initialize SQLite, seed books, and build ChromaDB embeddings:
```bash
python manage.py migrate
python manage.py seed_books
python manage.py embed_books --all
python manage.py runserver
```

### 2. Frontend
```bash
cd ../frontend
npm install
npm run dev
```

---

## Screenshots

All 6 PNG files are verified in `./screenshots/`:

| Dashboard | Library | Book Detail |
| :---: | :---: | :---: |
| ![Dashboard](./screenshots/dashboard.png) | ![Library](./screenshots/library.png) | ![Book Detail](./screenshots/book-detail.png) |

| Ask BookIQ | Add Book | Dashboard Overview |
| :---: | :---: | :---: |
| ![Ask BookIQ](./screenshots/ask.png) | ![Add Book](./screenshots/upload.png) | ![Dashboard 2](./screenshots/dashboard2.png) |

---

## Testing & Known Limitations

- **Tests (`3` local DRF API tests executed; `0` on GitHub `main`):** Public `main` contains **0 automated tests**. Running the uncommitted local workspace suite (`python manage.py test books.tests.test_api` via `bookiq\venv`) returned **`Ran 3 tests in 69.133s — OK`**, exercising fallback behavior because live Groq returned `401 Invalid API Key` (and emitting `[Observability] Failed to save RAGQueryLog: database table is locked`); live Groq generation remains **blocked on valid credentials**.
- **Deployment:** Not deployed (`local-only`).
- **Configuration & Hygiene:** `backend/bookiq/settings.py` defaults to `DEBUG=True`, `ALLOWED_HOSTS=["*"]`, `CORS_ALLOW_ALL_ORIGINS=True`, and an insecure fallback `SECRET_KEY`. `UserProfile.groq_api_key` is persisted unencrypted in SQLite. 4 study guides remain tracked on `main` (`backend/scrape_cache/` is untracked and gitignored).
