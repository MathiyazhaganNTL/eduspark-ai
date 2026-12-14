# EduSpark AI

## Project Overview

EduSpark AI is a full-stack, locally focused classroom-assistance platform for early-childhood educators. It accepts teacher observations as text or as uploaded audio, image, PDF, or plain-text files, analyzes the available context, and returns structured learning insights and age-appropriate classroom activities.

The application combines a React and TypeScript interface with a Python FastAPI backend. AI processing uses local or network-accessible Ollama models together with Whisper, NLLB, and pdfplumber. SQLite persists observations, AI results, embeddings, and extracted-file cache records.

Primary objectives:

- Convert raw classroom observations into structured educational insights.
- Identify learning difficulties and strengths.
- Map observations to curriculum topics and age groups.
- Recommend practical activities, materials, and durations.
- Support English, Arabic, French, and Spanish through the current user interface.
- Provide model-health monitoring and a demo fallback when the backend is unavailable.

## Repository Layout

```text
eduspark-ai/
├── backend/
│   ├── api/
│   │   └── routes.py              # FastAPI HTTP endpoints
│   ├── core/
│   │   └── config.py              # Environment variables and system defaults
│   ├── database/
│   │   ├── db.py                  # SQLAlchemy engine and sessions
│   │   └── models.py              # Observation and file-cache models
│   ├── models/
│   │   └── schemas.py             # Pydantic request and response models
│   ├── services/
│   │   ├── ai_service.py          # Multimodal analysis orchestration
│   │   ├── ollama_service.py      # llama3, Nomic embeddings, RAG, JSON parsing
│   │   ├── ocr_service.py         # LLaVA image interpretation
│   │   ├── pdf_service.py         # pdfplumber text extraction
│   │   ├── translation_service.py # NLLB non-English-to-English translation
│   │   └── whisper_service.py     # Whisper speech-to-text
│   ├── utils/
│   │   └── file_utils.py          # File classification and upload cleanup
│   └── main.py                    # FastAPI application entry point
├── src/
│   ├── components/                # Layout and reusable UI components
│   ├── hooks/                     # React hooks
│   ├── pages/                     # Application route views
│   ├── services/
│   │   └── api.ts                 # Axios backend client
│   ├── lib/                       # Shared utilities
│   └── test/                      # Vitest setup and tests
├── frontend/                      # Mirrored frontend workspace
├── public/                        # Root frontend static assets
├── package.json                   # Root frontend scripts and dependencies
├── requirements.txt               # Python dependencies
├── run_backend.sh                 # macOS/Linux backend launcher
├── run.ps1                        # Windows backend and frontend launcher
├── run.bat                        # Windows backend and frontend launcher
├── vite.config.ts                 # Root Vite configuration
└── README.md                      # Project introduction
```

The repository contains a root frontend (`src/`) and a second frontend workspace (`frontend/`). The Windows launch scripts start the `frontend/` copy, while the root scripts and Vite configuration operate the root frontend. When developing or packaging the application, explicitly choose and document the canonical frontend directory.

## Technology Stack

### Frontend

| Area | Technology |
|---|---|
| Framework | React 18 |
| Language | TypeScript 5 |
| Build tool | Vite |
| Routing | React Router 6 |
| Server state | TanStack Query 5 |
| HTTP client | Axios |
| Styling | Tailwind CSS 3 |
| Components | Radix UI and shadcn/ui patterns |
| Forms | React Hook Form and Zod |
| Charts | Recharts |
| Animation | Framer Motion |
| Icons | Lucide React |
| Notifications | Sonner |
| Unit testing | Vitest and Testing Library |
| End-to-end testing | Playwright |

### Backend

| Area | Technology |
|---|---|
| API framework | FastAPI |
| ASGI server | Uvicorn |
| Data validation | Pydantic |
| Database | SQLite through SQLAlchemy |
| Text generation | Ollama with `llama3:latest` |
| Vision | Ollama with `llava:latest` |
| Embeddings | Ollama with `nomic-embed-text:latest` |
| Speech-to-text | OpenAI Whisper |
| Translation | Hugging Face Transformers with NLLB-200 |
| PDF extraction | pdfplumber |
| Image processing | Pillow |
| Numerical similarity | NumPy |

## System Architecture

```text
                    ┌─────────────────────────────┐
                    │       React Interface       │
                    │ Dashboard / Submit / Insights│
                    │ Activities / Analytics / Status│
                    └──────────────┬──────────────┘
                                   │ Axios / REST
                                   ▼
                    ┌─────────────────────────────┐
                    │       FastAPI Backend       │
                    │ /health /teacher/analyze    │
                    │ /teacher/upload             │
                    └───────┬──────────┬──────────┘
                            │          │
              ┌─────────────┘          └──────────────┐
              ▼                                      ▼
  ┌──────────────────────┐                ┌──────────────────────┐
  │ Extraction Services  │                │      AI Services      │
  │ Whisper / LLaVA / PDF│                │ llama3 / NLLB / Nomic │
  └──────────┬───────────┘                └──────────┬───────────┘
             │                                       │
             └───────────────┬───────────────────────┘
                             ▼
                  ┌────────────────────┐
                  │  SQLite Database   │
                  │ Observations       │
                  │ File Cache         │
                  └────────────────────┘
```

## Core User Features

### Observation Submission

The submit page accepts:

- Free-form typed observation text.
- A single audio file: MP3, WAV, M4A, OGG, FLAC, or MP4.
- A single image: PNG, JPG, JPEG, BMP, TIFF, or WebP.
- A PDF document.
- A plain-text format: TXT, TEXT, MD, or CSV.

The interface supports English, Arabic, French, and Spanish. The backend configuration also defines a Tamil NLLB language mapping, although Tamil is not currently exposed as a route option in the reviewed UI.

### AI Insight Generation

The analysis pipeline:

1. Receives text or uploaded files.
2. Validates the request.
3. Transcribes audio with Whisper.
4. Describes image content and visible classroom context with LLaVA.
5. Extracts PDF or text content.
6. Translates non-English teacher text to English when required.
7. Splits and retrieves relevant sections for large documents.
8. Sends the synthesized context to Ollama `llama3:latest`.
9. Parses and normalizes the returned JSON.
10. Stores extracted content, embeddings, and AI results in SQLite.

Each insight contains:

- `identified_issue`
- `curriculum_topic`
- `age_group`
- `suggested_activity`
- `required_materials`
- `activity_duration`

The response may also include extracted text and extracted-file metadata for multimodal submissions.

### RAG and Document Retrieval

Documents exceeding `RAG_CHAR_THRESHOLD` (16,000 characters by default) are split into overlapping chunks. The Ollama Nomic embedding model embeds the query and each chunk. NumPy cosine similarity selects the most relevant chunks.

Default RAG settings:

| Setting | Default |
|---|---:|
| Chunk size | 1,500 characters |
| Chunk overlap | 300 characters |
| Retrieval limit | 6 chunks |
| RAG character threshold | 16,000 characters |

### Caching

Uploaded files are cached by a SHA-256 file hash combined with the selected language. Repeated uploads of the same file and language reuse their extracted text. Observation records and file caches are stored in `backend/eduspark.db`.

### Analytics and Activity Views

The current dashboard, analytics page, insights page, and activity library use local demonstration datasets. They are visual and informational views but are not yet fully connected to persisted observations in the SQLite database.

### Model Status

The status page polls `/health` every 10 seconds and reports:

- Ollama LLM availability.
- LLaVA vision availability.
- Nomic embedding availability.
- Whisper and FFmpeg availability.
- NLLB/Transformers availability.

The overall backend status is `healthy` only when all checked components are available; otherwise it is `degraded`.

### Demo Fallback

If a frontend analysis request or health request cannot reach the configured backend, the interface reports a connection error and the observation page substitutes a demonstration insight. This prevents the submit workflow from becoming unusable during backend downtime.

## Backend API

Base URL:

```text
http://localhost:8000
```

The default frontend API URL is `http://192.168.1.15:8000`. This can be changed under Settings and is persisted in browser `localStorage` under `eduai_api_url`.

### Health

```http
GET /health
```

Example response:

```json
{
  "status": "degraded",
  "models": {
    "Ollama LLM (llama3:latest)": "available",
    "LLaVA Vision (llava:latest)": "available",
    "Nomic Embed (nomic-embed-text:latest)": "available",
    "Whisper (Speech-to-Text)": "available",
    "NLLB-200 (Translation)": "available"
  }
}
```

### Text Analysis

```http
POST /teacher/analyze
Content-Type: application/json
```

Request:

```json
{
  "text": "The student is having difficulty counting from one to ten.",
  "language": "en"
}
```

Response:

```json
[
  {
    "identified_issue": "Difficulty with number counting",
    "curriculum_topic": "Early Mathematics",
    "age_group": "3-5 years",
    "suggested_activity": "Students hop along a number line while counting aloud.",
    "required_materials": ["Number line", "Flashcards"],
    "activity_duration": "15 minutes"
  }
]
```

### File and Multimodal Analysis

```http
POST /teacher/upload
Content-Type: multipart/form-data
```

Form fields:

| Field | Type | Required | Description |
|---|---|---:|---|
| `file` | File | No | Single-file upload compatibility field |
| `files` | File[] | No | One or more uploaded files |
| `text` | String | No | Optional teacher context |
| `language` | String | No | Language code; defaults to `en` |

The route accepts text-only submissions, one file, or a list of files. It rejects requests without text or files and rejects unsupported file-processing failures where no usable content is available.

Interactive API documentation is available at:

```text
http://localhost:8000/docs
```

## Database

SQLite is configured at:

```text
backend/eduspark.db
```

SQLAlchemy creates tables automatically during application startup.

### Observation Table

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `timestamp` | UTC creation timestamp |
| `language` | Selected language code |
| `file_type` | Audio, image, PDF, or text |
| `original_text` | Original teacher input |
| `extracted_text` | Whisper, LLaVA, PDF, or text extraction |
| `embedding_json` | Nomic embedding serialized as JSON |
| `ai_result` | Structured insight array serialized as JSON |

### File Cache Table

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `file_hash` | SHA-256 digest plus language suffix |
| `file_type` | Detected file category |
| `extracted_text` | Reusable extraction result |

Uploaded files are written temporarily to `backend/uploads/` and removed after processing.

## Configuration

The backend reads configuration from environment variables with the following defaults.

| Variable | Default | Purpose |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server base URL |
| `OLLAMA_LLM_MODEL` | `llama3:latest` | Structured insight model |
| `OLLAMA_VISION_MODEL` | `llava:latest` | Image understanding model |
| `OLLAMA_EMBED_MODEL` | `nomic-embed-text:latest` | Embedding model |
| `WHISPER_MODEL_SIZE` | `small` | Whisper model size |
| `NLLB_MODEL_NAME` | `facebook/nllb-200-distilled-600M` | Translation model |
| `CHUNK_SIZE` | `1500` | RAG chunk size |
| `CHUNK_OVERLAP` | `300` | RAG overlap |
| `RAG_TOP_K` | `6` | Number of retrieved chunks |
| `RAG_CHAR_THRESHOLD` | `16000` | Minimum size for RAG processing |

Example shell configuration:

```bash
export OLLAMA_BASE_URL="http://localhost:11434"
export OLLAMA_LLM_MODEL="llama3:latest"
export OLLAMA_VISION_MODEL="llava:latest"
export OLLAMA_EMBED_MODEL="nomic-embed-text:latest"
export WHISPER_MODEL_SIZE="small"
```

Supported backend language mappings:

| Code | NLLB language |
|---|---|
| `en` | English |
| `ar` | Arabic |
| `fr` | French |
| `es` | Spanish |
| `ta` | Tamil |

## Prerequisites

### Frontend

- Node.js 20 or newer.
- npm or Bun.
- A modern browser.

### Backend

- Python 3.10 or newer is recommended.
- `pip` or another Python package manager.
- FFmpeg for Whisper audio processing.
- Ollama for LLM, vision, and embedding services.
- Optional system-level GPU support for larger local models.

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd eduspark-ai
```

### 2. Create a Python environment

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Windows:

```powershell
python -m venv venv
venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Install FFmpeg

Verify FFmpeg is available:

```bash
ffmpeg -version
```

Without FFmpeg on `PATH`, Whisper cannot process audio reliably.

### 4. Install and start Ollama

Install Ollama, then pull the required models:

```bash
ollama pull llama3:latest
ollama pull llava:latest
ollama pull nomic-embed-text:latest
```

Start Ollama and verify that the server is reachable at `http://localhost:11434`.

### 5. Install frontend dependencies

For the root frontend:

```bash
npm install
```

For the mirrored `frontend/` workspace:

```bash
cd frontend
npm install
cd ..
```

Bun lockfiles are present, but npm commands are also defined in the reviewed package scripts.

## Running the Project

### Start the backend

macOS/Linux:

```bash
chmod +x run_backend.sh
./run_backend.sh
```

Or directly:

```bash
source .venv/bin/activate
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Windows:

```powershell
.\run.ps1
```

The backend can also be started from the `backend/` directory:

```powershell
cd backend
..\venv\Scripts\uvicorn.exe main:app --reload
```

### Start the frontend

Root frontend:

```bash
npm run dev
```

Mirrored frontend:

```bash
cd frontend
npm run dev
```

The Vite development server uses port `8080`.

Open:

```text
http://localhost:8080
```

API documentation:

```text
http://localhost:8000/docs
```

## Frontend Routes

| Route | View | Purpose |
|---|---|---|
| `/` | Dashboard | Classroom summary and representative charts |
| `/submit` | Submit Observation | Text, audio, image, or PDF analysis |
| `/insights` | AI Insights | Display generated or demonstration insights |
| `/activities` | Activity Library | Filterable classroom activity cards |
| `/analytics` | Analytics | Learning trends and curriculum distributions |
| `/status` | Model Status | Live backend and model health |
| `/settings` | Settings | Backend URL and teacher preferences |

## Frontend Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Create a production build |
| `npm run build:dev` | Create a development-mode build |
| `npm run preview` | Preview the production build |
| `npm run test` | Run Vitest once |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run lint` | Run ESLint |

## Testing

### Unit test

```bash
npm run test
```

The Vitest setup includes a basic example test. The project also defines Testing Library dependencies for component tests.

### Watch mode

```bash
npm run test:watch
```

### End-to-end tests

```bash
npx playwright test
```

Playwright configuration and fixtures are present at:

- `playwright.config.ts`
- `playwright-fixture.ts`

### Backend health validation

```bash
curl http://localhost:8000/health
```

Text API validation:

```bash
curl -X POST http://localhost:8000/teacher/analyze \
  -H "Content-Type: application/json" \
  -d '{"text":"The student cannot recognize numbers 1 to 10.","language":"en"}'
```

## Production Build

Build the frontend:

```bash
npm run build
```

The generated static assets are placed in `dist/` by Vite.

For deployment:

1. Build the frontend and serve `dist/` through a static server or CDN.
2. Deploy the FastAPI backend on a host reachable by the frontend.
3. Configure CORS and replace `allow_origins=["*"]` with explicit trusted origins.
4. Set the backend URL under Settings or update the frontend default.
5. Ensure Ollama, Whisper dependencies, FFmpeg, and NLLB assets are available on the backend host.
6. Use a production ASGI server configuration and persistent storage.

## Security and Privacy Considerations

- Uploaded observations may contain identifiable student or teacher information.
- The application currently stores extracted text and AI results in a local SQLite database.
- The backend currently enables CORS for every origin.
- No authentication or authorization layer is present in the reviewed implementation.
- API URLs are stored only in browser `localStorage`.
- Uploaded files are temporary and are cleaned after analysis; database records and cache entries remain.
- NLLB model files may be downloaded automatically by Transformers when not already cached.
- Do not expose the default CORS configuration or SQLite-backed API publicly without adding access control, TLS, validation, retention rules, and encrypted storage.

## Current Limitations

- The dashboard, activity library, insights, and analytics pages contain demonstration data and are not yet fully driven by database results.
- Settings preferences for teacher name, preferred language, and notifications are local React state and are not persisted except for the API URL.
- There is no user registration or login system.
- There is no role or permission model.
- The backend does not expose CRUD endpoints for retrieving or deleting stored observations.
- Text and file result history is stored but not yet presented through a dedicated historical analysis API.
- The frontend fallback replaces backend failures with a static sample insight.
- The current API health check is not included on a root route beyond `/health`.
- There are two frontend directories, and they may drift apart unless maintained together.
- Audio and image processing require significant memory and may be slow on CPU-only hosts.
- NLLB and Whisper models are downloaded or loaded locally and require sufficient disk and memory.
- CORS is permissive and the API has no rate limiting.
- The SQLite database is suitable for local or small deployments, not concurrent distributed production workloads.

## Troubleshooting

### Backend cannot start

- Confirm Python dependencies are installed.
- Verify that port `8000` is not already occupied.
- Run the backend from the repository root for package-style imports.
- Confirm `uvicorn` is installed in the active environment.

### Frontend cannot reach the backend

- Open `/status` and verify connectivity.
- Confirm the API URL in Settings.
- Verify the backend is running at `http://localhost:8000`.
- When using a LAN backend, use an address reachable from the browser, such as `http://192.168.1.15:8000`.

### Ollama models are unavailable

```bash
ollama list
ollama pull llama3:latest
ollama pull llava:latest
ollama pull nomic-embed-text:latest
```

### Audio transcription fails

- Install FFmpeg and add it to `PATH`.
- Confirm the selected file is MP3, WAV, M4A, OGG, FLAC, or MP4.
- Confirm the file contains clear audible speech.
- Try a smaller or larger Whisper model by setting `WHISPER_MODEL_SIZE`.

### Image analysis fails

- Confirm `llava:latest` is pulled.
- Confirm the image is a supported format.
- Verify Ollama is reachable from `OLLAMA_BASE_URL`.

### Translation fails

- Confirm internet or model-cache access is available during the first NLLB download.
- Confirm the `transformers`, `torch`, and `sentencepiece` dependencies are installed as required by the environment.
- Verify that the selected language code is defined in `NLLB_LANG_MAP`.

### Database issues

- Confirm `backend/eduspark.db` is writable.
- Confirm the backend process has permission to create `backend/uploads/`.
- Inspect application logs for SQLAlchemy or file-cache errors.

## Development Guidance

- Keep API response fields synchronized between `backend/models/schemas.py` and `src/services/api.ts`.
- Prefer central configuration values from `backend/core/config.py`.
- Keep extracted-file cleanup in the route or orchestration layer after processing is complete.
- Add database migrations before schema changes in production.
- Replace static dashboard and insight data with queries backed by `Observation` records.
- Introduce authenticated teacher accounts and school/classroom scoping before multi-user deployment.
- Split large AI functions only when tests or maintainability justify it.
- Add integration tests for each extraction path and API route.
- Add frontend tests for text submission, file submission, fallback behavior, and settings persistence.
- Define a canonical frontend workspace and remove or synchronize duplicate frontend code.