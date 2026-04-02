# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Is This

Fediway is a server-side algorithmic feed framework for Mastodon instances. It implements a three-stage recommendation pipeline: **Candidate Sourcing** (~1000 posts) → **Ranking** (ML model) → **Sampling** (heuristics for diversity), and exposes the result via a Mastodon-compatible REST API.

## Commands

All commands use the `uv` package manager.

```bash
# Install dependencies
uv sync                    # core only
uv sync --all-extras       # everything (dev, ml, vectors, embeddings, streaming, etc.)

# Run tests
uv run pytest                      # all tests
uv run pytest tests/test_api/      # specific directory
uv run pytest -k "test_name"       # single test by name
uv run pytest --cov                # with coverage

# Lint / format
uv run ruff check .
uv run ruff format .
uv run ruff format --check .       # CI-style check

# Run services
uv run uvicorn apps.api.main:app --reload                          # API server
uv run faststream run apps.streaming.main:app                      # Kafka consumer
uv run celery -A apps.worker.main worker --loglevel=info           # Celery worker
uv run celery -A apps.worker.main:app beat --loglevel=info         # Celery beat

# CLI
uv run fediway <command>
```

## Architecture

### Application Layer (`apps/`)

- **`api/`** — FastAPI app factory (`main.py`). Routes split into `v1/` (Mastodon-compatible: timelines, trends) and `v2/` (Fediway-specific). OAuth middleware handles Mastodon auth. Dependency injection in `dependencies/`.
- **`worker/`** — Celery tasks + beat scheduler (Redis broker). Handles periodic background jobs like updating trending sources.
- **`streaming/`** — FastStream handlers for real-time Kafka event processing (optional).
- **`cli/`** — Typer CLI with subcommands: `feast`, `orbit`, `kafka`, `qdrant`, `risingwave`, `sources`.
- **`embedding/`** / **`orbit/`** — Optional standalone embedding and community graph services.

### Recommendation Engine (`modules/fediway/`)

The core pipeline lives in `modules/fediway/feed/`:

- **`Pipeline`** — Chains pluggable steps: `SourcingStep` → `RankingStep` → `SamplingStep` → `RememberStep` → `FallbackStep` → `PaginationStep`.
- **`Feed`** — Abstract base class. Subclass this to define a custom feed by composing sources, a ranker, a sampler, and heuristics.
- **`CandidateList`** — Carries posts between pipeline stages.
- **Samplers** — `TopKSampler`, `InverseTransformSampler`, `WeightedGroupSampler`.

Supporting components:

- **`sources/`** — Abstract `Source` class. Concrete: `db.py` (PostgreSQL), `statuses.py`.
- **`rankers/`** — Abstract `Ranker` class. Concrete: `stats.py` (`SimpleStatsRanker`).
- **`heuristics/`** — Diversity heuristics applied during sampling.
- **`embedding/`** — Content-based embeddings (requires `--extra embeddings`).
- **`models/`** — ClickHouse, PostgreSQL, and RisingWave data models.

### Mastodon Data Layer (`modules/mastodon/`)

SQLModel definitions matching the Mastodon PostgreSQL schema: `Status`, `Account`, `Follow`, `Favourite`, `Tag`, `Topic`, `MediaAttachment`, etc. `paperclip/` handles Mastodon's file URL construction convention.

### Configuration (`config/`)

Pydantic `BaseSettings` throughout. The root `config` object (from `config/__init__.py`) has subconfigs: `api`, `cors`, `postgres`, `redis`, `kafka`, `feast`, `qdrant`, `risingwave`, `fediway`, `feeds`, `logging`, etc. Configure via environment variables; see `.env.example`.

### Shared Utilities (`shared/`)

Service clients (DB, Redis, Kafka, Qdrant, RisingWave, Feast) and common utilities live here. Imported by both `apps/` and `modules/`.

### Database Migrations

- `migrations/postgres/` — Alembic migrations for the main PostgreSQL database.
- `migrations/risingwave/` — Separate Alembic migrations for RisingWave.

## Optional Extras

Many components are gated behind optional dependency groups:

| Extra | Enables |
|---|---|
| `vectors` | Qdrant vector search |
| `embeddings` | Sentence-transformers |
| `streaming` | Kafka / FastStream |
| `ml` | scikit-learn, LightGBM |
| `features` | Feast feature store |
| `orbit` | NetworkX graph embeddings |
| `geo` | MaxMindDB geo-location |

## Key Conventions

- Python 3.10+, async/await throughout, `pytest-asyncio` with `asyncio_mode=auto`.
- Ruff for linting and formatting (100-char lines, E/F/I/W rules). Pre-commit hooks enforce this.
- Type hints are expected everywhere.
- Infrastructure dependencies (PostgreSQL, Redis, RisingWave) are required for integration tests; see `docker-compose` for local setup.
