# AI-Based Personalized E-Reader Platform

A full-stack web application that combines an EPUB reader with multiple machine learning models to deliver personalized book recommendations, AI-powered summaries, a RAG-based book assistant, reading-speed prediction, and reader clustering analytics.

Diploma project — Astana IT University, specialty 6B06101 (Computer Science), 2025.
Author: **Begaidar Sailaubayev**

---

## Features

- **EPUB Reader** — chapter-by-chapter reading with progress tracking, font/spacing/theme controls.
- **Hybrid Recommendation Engine** — SVD collaborative filtering (`scikit-surprise`) + TF-IDF content-based fallback + recency fallback.
- **Extractive Summaries** — graph-based TextRank using `networkx` PageRank over a TF-IDF sentence-similarity matrix.
- **Abstractive Summaries** — locally hosted Ollama LLM (Qwen3:4b) with language-aware prompts (English, Russian, Kazakh).
- **RAG Book Assistant** — `multilingual-e5-large` sentence embeddings stored in PostgreSQL via `pgvector`, top-k semantic retrieval + LLM streaming response.
- **General Book Assistant** — open-ended literary chat with library-context injection.
- **Reading Speed Prediction** — XGBoost regression on chapter/genre/time/user features.
- **Reader Clustering** — K-Means with automatic `k` selection (silhouette score) + t-SNE visualization.
- **Text-to-Speech** — `edge-tts` neural voice synthesis streamed as MP3.
- **Vocabulary Service** — NLTK/WordNet definitions, synonyms, antonyms, examples.
- **Authentication** — JWT (python-jose) + bcrypt password hashing.
- **Trilingual UI** — `react-i18next` with English, Russian, Kazakh translations.
- **ML Evaluation Dashboard** — live RMSE, MAE, Precision@K, Recall@K, Silhouette, CH, DB metrics via `/api/ml/report`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | FastAPI 0.115, Uvicorn |
| Database | PostgreSQL 16 + `pgvector` |
| ORM / Migrations | SQLAlchemy 2.0 (async) + Alembic |
| Auth | python-jose (JWT) + bcrypt 4.2.1 |
| EPUB Parsing | ebooklib, BeautifulSoup4, lxml |
| Recommendations | scikit-surprise (SVD), scikit-learn (TF-IDF) |
| Summarization | networkx, scikit-learn |
| Embeddings | sentence-transformers (`multilingual-e5-large`) |
| Speed Prediction | XGBoost |
| Clustering | scikit-learn (KMeans + t-SNE) |
| LLM | Ollama (Qwen3:4b) via httpx |
| TTS | edge-tts |
| Vocabulary | NLTK |
| Frontend | React 19 + TypeScript, Vite |
| UI | Material-UI 7, Recharts, Zustand |
| Containers | Docker, docker-compose |

---

## Project Structure

```
diplom/
├── backend/
│   ├── app/
│   │   ├── auth/              # JWT helpers & FastAPI dependencies
│   │   ├── ml/                # SVD, TF-IDF, TextRank, XGBoost, KMeans, metrics
│   │   ├── models/            # SQLAlchemy ORM models
│   │   ├── routers/           # FastAPI endpoint modules
│   │   ├── schemas/           # Pydantic request/response models
│   │   ├── services/          # Business logic (AI, embedding, recommendation, TTS)
│   │   ├── config.py          # pydantic-settings (.env loader)
│   │   ├── database.py        # Async engine + session
│   │   └── main.py            # FastAPI app entrypoint
│   ├── alembic/               # DB migrations
│   ├── scripts/               # Gutenberg bulk import, etc.
│   ├── test_health.py
│   ├── test_epub_upload.py
│   ├── test_full.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/        # Reader, summary panels, RAG chat, etc.
│   │   ├── pages/             # Library, Reader, Profile, Dashboard, Assistant
│   │   ├── services/          # Axios API client
│   │   ├── store/             # Zustand auth store
│   │   ├── i18n/              # en.json / ru.json / kk.json
│   │   └── types/
│   ├── package.json
│   └── vite.config.ts
├── screenshots/               # PNG screenshots used by the thesis
├── docker-compose.yml         # PostgreSQL + Redis
└── README.md
```

---

## Prerequisites

- **Python 3.11+**
- **Node.js 20+** and npm
- **Docker Desktop** (for PostgreSQL + pgvector and Redis)
- **Ollama** — https://ollama.com (for local LLM inference)

---

## Installation

### 1. Clone the repository

```powershell
git clone <repo-url>
cd diplom
```

### 2. Start PostgreSQL (with pgvector) and Redis

```powershell
docker-compose up -d
```

This launches:
- PostgreSQL 16 + pgvector on `localhost:5433`
- Redis on `localhost:6379`

### 3. Create the `.env` file in the project root

```ini
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5433/ai_book_reader
DATABASE_URL_SYNC=postgresql://postgres:postgres@localhost:5433/ai_book_reader
SECRET_KEY=change-me-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=qwen3:4b
EMBEDDING_MODEL=intfloat/multilingual-e5-large
REDIS_URL=redis://localhost:6379/0
APP_HOST=0.0.0.0
APP_PORT=8000
DEBUG=true
```

### 4. Backend setup

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Run migrations:

```powershell
alembic upgrade head
```

### 5. Frontend setup

```powershell
cd ../frontend
npm install
```

### 6. Pull the Ollama model

In a separate terminal:

```powershell
ollama pull qwen3:4b
```

Ollama auto-starts as a background service on Windows after installation. To verify:

```powershell
curl http://localhost:11434/api/tags
ollama list
```

---

## Running the App

### Start the backend

From `backend/` with the virtualenv activated:

```powershell
uvicorn app.main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

### Start the frontend

From `frontend/`:

```powershell
npm run dev
```

App: http://localhost:5173

---

## Running Tests

From `backend/`:

```powershell
pytest test_health.py test_epub_upload.py test_full.py
```

---

## ML Model Training

Models are trained automatically when sufficient data accumulates:
- **SVD recommender**: retrained when ≥10 new ratings accumulate (cold-start handled by TF-IDF fallback).
- **XGBoost speed predictor**: trained when ≥10 reading sessions exist.
- **K-Means clustering**: best `k` ∈ [3, 8] selected by silhouette score.

Manual retraining:

```http
POST /api/ml/train
```

Full evaluation report:

```http
GET /api/ml/report
```

---

## Key API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login, receive JWT |
| GET | `/api/auth/me/stats` | Aggregated user reading statistics |
| POST | `/api/books/upload` | Upload EPUB file |
| GET | `/api/books/{id}/chapters` | List chapters |
| GET | `/api/books/{id}/reading-time` | Personalized reading time estimate |
| GET | `/api/ai/summary/{chapter_id}` | Chapter summary (TextRank or LLM) |
| POST | `/api/ai/chat` | RAG Q&A about a specific book |
| POST | `/api/assistant/chat` | General book chat assistant |
| GET | `/api/recommendations/` | Personalized recommendations |
| POST | `/api/ratings/` | Submit a book rating |
| GET | `/api/tts/{chapter_id}` | Stream TTS audio |
| GET | `/api/vocabulary/{word}` | Word definition |
| GET | `/api/ml/report` | Full ML evaluation report |

---

## Common Issues

**Registration returns 500: `password cannot be longer than 72 bytes`**
Caused by a mismatch between old `passlib` and modern `bcrypt`. This project uses direct `bcrypt` calls (`bcrypt==4.2.1`) — make sure no `passlib` is installed:

```powershell
pip uninstall passlib -y
pip install bcrypt==4.2.1
```

**`ModuleNotFoundError: No module named 'app'`**
Run uvicorn from the `backend/` directory (the `app` package lives at `backend/app/`).

**Ollama: `listen tcp 127.0.0.1:11434: bind: Only one usage of each socket address`**
Ollama is already running as a background service. Verify with `curl http://localhost:11434/api/tags`.

**AI assistant returns nothing / errors out**
Confirm the model is pulled: `ollama list`. If missing: `ollama pull qwen3:4b`.

---

## License

This project was developed as a bachelor's diploma work at Astana IT University. All source code is provided for academic and educational purposes.
