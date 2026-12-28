# Louk Eyvan API

> FastAPI backend for **Louk Eyvan (លក់អីវ៉ាន់)**, built on Python 3.12+ with `pip`, Hatchling, SQLAlchemy/Alembic, `pgvector`, and LangGraph.

## Prerequisites

* Python **3.12+**
* PostgreSQL with **`pgvector`** extension
* Redis
* **Ollama** (local dev: `gemma4:12b` and `bge-m3`) or an **OpenRouter** API key (prod)

## Setup

```bash
cd api
cp .env.example .env
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev]"
```

## Database & Seed

Run migrations first, verify the database matches your SQLAlchemy models, then seed starter data:

```bash
alembic upgrade head
alembic current
alembic check
python -m nexus.cmd.seed
# or, if configured in pyproject.toml [project.scripts]:
# nexus run seed
```

## Run

```bash
uvicorn nexus.main:app --reload
```

Interactive API docs are available at `http://localhost:8000/docs`.

## Checks & Tests

```bash
ruff check src/nexus
mypy src/nexus
pytest
```
## Environment Configuration

Copy the template and update your local values (never commit `.env`):

```bash
cp .env.example .env
```

Generate the required security keys:

```bash
# JWT_SECRET_KEY
python -c "import secrets; print(secrets.token_urlsafe(32))"

# ENCRYPTION_KEY (Fernet 32-byte base64)
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

### Key Variables
| Group | Variable | Default / Example | Notes |
| :--- | :--- | :--- | :--- |
| **App** | `APP_NAME` | `"Louk Eyvan API"` | API display title |
| | `ENVIRONMENT` / `DEBUG` | `development` / `true` | Set `production` / `false` in prod |
| | `API_V1_PREFIX` | `/api/v1` | Base route prefix |
| | `CORS_ORIGINS` | `["http://localhost:5173"]` | Allowed frontend origins |
| **Database & Cache** | `DATABASE_URL` | `postgresql+asyncpg://nexus:<password>@localhost:5432/nexus` | Async PostgreSQL (`pgvector`) |
| | `TEST_DATABASE_URL` | `postgresql+asyncpg://nexus:<password>@localhost:5432/nexus_test` | Isolated test database |
| | `REDIS_URL` | `redis://localhost:6379/0` | Cache and background queues |
| **Security & Auth** | `JWT_SECRET_KEY` | `replace-with-strong-random-secret` | Signing key for access tokens |
| | `REFRESH_COOKIE_SECURE` | `false` | Set `true` over HTTPS in prod |
| | `ENCRYPTION_KEY` | `replace-with-fernet-key` | Encrypts stored provider API keys |
| **LLM & Embeddings** | `LLM_PROVIDER` | `ollama` | `ollama` (dev) or `openrouter` (prod) |
| | `OLLAMA_MODEL` / `EMBEDDING_MODEL` | `gemma4:12b` / `bge-m3` | Local Ollama models |
| | `OPENROUTER_API_KEY` | *(empty)* | Required when `LLM_PROVIDER=openrouter` |
| **Storage** | `STORAGE_BACKEND` | `local` | `local` (`data/uploads/`) or `minio` |
| **Commerce** | `DEFAULT_CURRENCY` / `DEFAULT_EXCHANGE_RATE_KHR` | `USD` / `4000` | Dual USD/KHR pricing |
| | `DEFAULT_LANGUAGE` | `km` | Supports `["en","km"]` |




## Data Directory

* `data/seed/` — Committed starter files (`products.json`, `store_knowledge.md`, `sales_finetune.jsonl`).
* `data/uploads/` — Runtime uploads such as product images and KHQR payment slips (gitignored).
* `data/finetune/` — Exported fine-tuning datasets and evaluation outputs (gitignored).
* `data/cache/` — Local temporary and embedding cache (gitignored).

## Project Structure

```text
api/
├── .env.example
├── .gitignore
├── README.md
├── pyproject.toml
├── alembic.ini
├── migrations/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
├── data/
│   ├── seed/
│   ├── uploads/
│   ├── finetune/
│   └── cache/
├── tests/
└── src/nexus/
    ├── main.py
    ├── py.typed
    ├── cmd/
    ├── core/
    │   ├── middleware/
    │   └── security/
    ├── infrastructure/
    │   ├── cache/
    │   ├── database/
    │   ├── messaging/
    │   ├── storage/
    │   └── vector/
    ├── llms/
    ├── shared/
    └── modules/
        ├── agent/
        │   └── engine/
        ├── auth/
        ├── chat/
        ├── commerce/
        ├── finetune/
        ├── knowledge/
        │   └── ingestion/
        ├── memory/
        │   └── stores/
        ├── models/
        ├── telemetry/
        └── tools/
            └── runtime/
```

## Architecture Boundaries

> Each domain under `src/nexus/modules/` follows a strict layered layout (`router` → `service` → `repository` → `models`):

* `router.py` — HTTP endpoints and routing.
* `schemas.py` — Pydantic request/response contracts and validation.
* `deps.py` — FastAPI dependencies (auth, DB session).
* `service.py` — Business logic, orchestration, and cross-module coordination.
* `repository.py` — SQLAlchemy queries and persistence logic only.
* `models.py` — Database table definitions (SQLAlchemy ORM).
