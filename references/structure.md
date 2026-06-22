# Structure reference (domain-driven FastAPI)

Annotated target layout. Read this before generating the skeleton.

```
project-root/
├── app/                          # the Python package (has __init__.py)
│   ├── __init__.py
│   ├── main.py                   # FastAPI() instance, mounts /api/v1, exposes /health
│   │
│   ├── core/                     # infrastructure — NO business logic lives here
│   │   ├── __init__.py
│   │   ├── config.py             # Settings(BaseSettings) via pydantic-settings
│   │   ├── database.py           # async engine + async_sessionmaker
│   │   └── logger.py             # structured logging setup
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py               # cross-cutting deps: get_db, pagination params, auth
│   │   └── v1/
│   │       ├── __init__.py
│   │       └── router.py         # APIRouter that include_router()s every domain
│   │
│   ├── shared/                   # generic building blocks reused by every domain
│   │   ├── __init__.py
│   │   ├── base_model.py         # DeclarativeBase + common columns (id, timestamps)
│   │   ├── base_repository.py    # generic async CRUD against a model
│   │   └── base_service.py       # thin orchestration layer over a repository
│   │
│   ├── incidents/                # ── a DOMAIN: everything for this feature, together ──
│   │   ├── __init__.py
│   │   ├── router.py             # APIRouter(prefix="/incidents", tags=["incidents"])
│   │   ├── schemas.py            # Pydantic: Create / Update / Read  (or schemas/ package)
│   │   ├── models.py             # SQLAlchemy model(s) for this domain
│   │   ├── repository.py         # data access — subclasses BaseRepository
│   │   ├── service.py            # business logic — subclasses/uses BaseService
│   │   ├── dependencies.py       # domain-specific deps (optional)
│   │   └── exceptions.py         # domain errors (optional)
│   │
│   └── users/                    # another domain, identical shape
│       └── ...
│
├── alembic/                      # ← AT REPO ROOT, not inside app/
│   ├── env.py                    # async-aware (see alembic_env.py.template)
│   ├── script.py.mako
│   └── versions/
├── alembic.ini
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py               # async test DB + AsyncClient fixtures
│   ├── test_health.py            # boots the app — the minimum viable test
│   └── incidents/
│       └── test_router.py
│
├── pyproject.toml                # uv deps + ruff + [tool.fastapi] entrypoint
├── uv.lock
├── docker-compose.yml            # app + postgres (healthcheck + volume)
├── Dockerfile                    # python:3.12-slim + uv
├── Makefile
├── .env.example
├── .env                          # gitignored
├── .gitignore
└── README.md
```

## Rationale per folder

**`core/`** — Infrastructure only: how to read config, how to talk to the DB, how to log.
No domain knowledge. If you'd reuse it verbatim in a totally different app, it belongs here.

**`api/`** — The HTTP edge. `deps.py` holds dependencies that aren't tied to one domain
(`get_db`, pagination, current-user). `v1/router.py` is a pure assembler: it imports each
domain's `router` and `include_router`s them. Versioning is centralized here — bumping to
v2 means a new `api/v2/` aggregator, while domains stay untouched.

**`shared/`** — The generic CRUD machinery (`BaseRepository`, `BaseService`, `BaseModel`)
that every domain leans on. Keeps each domain's `service.py`/`repository.py` to just the
behavior that's actually specific.

**`<domain>/`** — The heart of the layout. A domain is a vertical slice: router → service →
repository → model, plus its schemas and errors. Editing a feature = editing this one folder.
Domains should depend on `core`, `shared` and `api.deps` — and ideally NOT on each other.
If two domains constantly import one another, that's a smell: either they're really one
domain, or you need an explicit boundary (an interface in `shared/`, or events).

**`alembic/` at root** — Convention almost everyone expects; keeps migrations out of the
importable application package and avoids `app.alembic` weirdness.

## Schemas: file vs package

Default to a single `schemas.py` per domain. Promote it to a `schemas/` package
(`create.py`, `update.py`, `read.py`, `filters.py`) ONLY when one file would hold many
classes (complex entity, nested payloads, lots of filters). Don't pre-create empty
subpackages — add the hierarchy when a file actually overflows, not before.

## The dependency rule of thumb

Allowed import directions:

```
domain  →  shared, core, api.deps        ✅
api.v1.router  →  every domain.router    ✅  (it's the assembler)
core, shared  →  (nothing app-specific)  ✅  (they're the base)
domain_a  →  domain_b                     ⚠️  avoid; if frequent, rethink boundaries
core/shared  →  a domain                  ❌  never (inverts the dependency)
```
