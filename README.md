# ClassPilot AI

ClassPilot is a tutoring-center app for turning a syllabus into editable lecture notes and an assessment, then helping teachers and students track learning. The frontend is built with Next.js; a FastAPI service handles the API, SQLite persistence, and Gemini-powered generation.

## What it can do

- **Teachers:** create a unit from syllabus text, review and edit its notes and questions, add reference documents, regenerate content, and publish the unit.
- **Learning support:** review weak-topic performance, create targeted remediation assignments, and generate weekly reports.
- **Students:** open published units, complete assessments, review grading feedback, practice explaining topics in Feynman Mode, and request hints or follow-up practice.

## Requirements

- Node.js and npm
- Python 3.10 or newer
- A Google Gemini API key for AI generation, grading, embeddings, and related features

## Run locally

1. Set `GEMINI_API_KEY` in the backend terminal before starting the API. The backend reads process environment variables directly; it does not load `.env` files. In PowerShell, run `$env:GEMINI_API_KEY="your-key"`. In macOS or Linux, run `export GEMINI_API_KEY="your-key"`. You can also set `GEMINI_MODEL`, `GEMINI_EMBEDDING_MODEL`, and `REPORT_INTERVAL_MS` there if needed.

2. In a terminal, install and run the API:

   **Windows PowerShell**

   ```powershell
   cd backend
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   uvicorn main:app --reload --port 8000
   ```

   **macOS / Linux**

   ```bash
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   uvicorn main:app --reload --port 8000
   ```

3. In a second terminal at the repository root, install and start the frontend:

   ```bash
   npm ci
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000). The interactive API docs are available at [http://localhost:8000/docs](http://localhost:8000/docs).

The frontend proxies `/api/*` to `http://127.0.0.1:8000` by default. Set `BACKEND_URL` in the root `.env` to use a different API address.

## Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| `GEMINI_API_KEY` | API key used by Gemini features | Required for AI features |
| `GEMINI_MODEL` | Text-generation model | `gemini-3.6-flash` |
| `GEMINI_EMBEDDING_MODEL` | Embedding model for reference materials | `gemini-embedding-001` |
| `REPORT_INTERVAL_MS` | In-process report scheduler interval in milliseconds | `600000` (10 minutes) |
| `BACKEND_URL` | Backend target for the frontend API proxy | `http://127.0.0.1:8000` |

The root `.env.example` documents the available settings. Next.js loads its settings from the root `.env`; export Gemini and scheduler settings in the backend process environment before launching Uvicorn. The scheduler interval is set to a short demo cadence; production deployments should use an appropriate scheduler or queue.

## Project layout

```text
app/       Next.js pages and shared layout
lib/       Frontend API client, types, and charts
backend/   FastAPI service, routes, SQLite access, AI, and reports
public/    Static assets
```

The application database is SQLite and is created by the backend. See [`backend/README.md`](backend/README.md) for backend details.

## Useful commands

Run these from the repository root:

```bash
npm run dev    # Start the Next.js development server
npm run build  # Build the frontend for production
npm run start  # Serve the production build
npm run lint   # Run ESLint
```
