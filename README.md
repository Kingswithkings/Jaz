# Jaz

Jaz is a learning platform for children with oversight for their parents. Children get a learning companion, homework and quiz help, a creativity studio, learning goals and paths, and moderated peer spaces. Parents get a dashboard, safety settings, alerts about unsafe browsing, and daily or weekly PDF reports.

## Architecture

| Part | Location | Stack |
|---|---|---|
| Web client | `jaz-frontend/` | Next.js 16 (App Router), React 19, Tailwind CSS 4, Axios |
| API | `jaz-backend/app/` | FastAPI, Pydantic, SQLAlchemy 2 |
| Database | configured by `DATABASE_URL` | PostgreSQL (any SQLAlchemy URL works) |
| Text generation and classification | `routers/*`, `safety_classifier.py` | OpenAI Chat Completions (`gpt-4o-mini`) |
| Per-child memory | `vector_store.py` | `sentence-transformers/all-MiniLM-L6-v2` embeddings in a Pinecone index, one namespace per child |
| Reports and alerts | `report_service.py` | ReportLab PDFs, SMTP e-mail |

The API has 14 routers: `auth`, `children`, `ai`, `parents`, `feed`, `social`, `internet`, `communities`, `creativity`, `homework`, `quiz`, `safety`, `goals` and `learning-path`. Interactive documentation is served at `/docs` when the backend is running.

Safety works in four layers:

1. Every generation prompt carries child-safety rules.
2. Child posts and community messages are moderated, and browsing records are labelled `educational`, `neutral` or `unsafe`.
3. Parents set blocked and allowed categories, strict or balanced mode, and a daily screen-time limit.
4. An unsafe browsing label e-mails the parent when monitoring is on.

## Running locally

### Backend

```bash
cd jaz-backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# create .env with the variables below
uvicorn app.main:app --reload
```

Environment variables (`jaz-backend/.env`):

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | yes | SQLAlchemy database URL, for example `postgresql://user:pass@localhost/jaz` |
| `SECRET_KEY` | yes | Secret used to sign login tokens |
| `OPENAI_API_KEY` | yes | Model provider key |
| `PINECONE_API_KEY` | no | Turns on per-child memory. Without it the companion works without memory |
| `PINECONE_INDEX_NAME`, `PINECONE_CLOUD`, `PINECONE_REGION` | no | Index settings (defaults `jaz-memory`, `aws`, `us-east-1`) |
| `HF_EMBEDDING_MODEL`, `HF_TOKEN` | no | Embedding model override and Hugging Face token |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_EMAIL`, `SMTP_PASSWORD` | no | Needed to e-mail reports and safety alerts |
| `REPORTS_DIR` | no | Where PDF reports are written (default `reports`) |

### Frontend

```bash
cd jaz-frontend
npm ci
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000 npm run dev
```

Open http://localhost:3000.

## Status

Jaz is a prototype. Before it handles real children's data, it needs per-request authentication and ownership checks on child-scoped endpoints, fail-closed handling of classifier output, and enforcement of parental category and screen-time settings. The technical report lists these with tests for each.

## Licence

Released under the MIT Licence. See [LICENSE](LICENSE).
