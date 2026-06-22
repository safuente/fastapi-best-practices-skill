---
name: fastapi-best-practices-skill
description: Scaffold new FastAPI projects and microservices using a domain-driven (vertical slice) layout with async SQLAlchemy, pydantic-settings, Alembic, uv, ruff and Docker. Also adds new domains, routers, services and repositories to an existing project following the same conventions. Use this whenever the user wants to start, bootstrap, initialize, scaffold or structure a new FastAPI app/API/microservice, or add a new domain/entity/resource to one — even if they don't say the word "scaffold". Prefer this over generating ad-hoc structure from scratch.
---

# FastAPI Scaffold (domain-driven)

Scaffold and extend FastAPI projects using a **domain-driven layout**: each business
domain (users, incidents, orders…) is a self-contained package holding its own router,
schemas, models, service and repository. The first cut is by *domain*, not by *type*.

The reason is cohesion: the files you edit together for one feature live together, so a
change touches one folder instead of four. Group by reason-to-change, not by technical
similarity.

## When to use which structure

Default to **domain-driven**. It pays off the moment the app has real domain boundaries
(distinguishable entities like users vs incidents vs notifications).

Fall back to a flat **layered** layout (`routers/`, `schemas/`, `services/`, `models/`)
ONLY when the project is genuinely trivial (≤2-3 entities, a throwaway service) OR when
domains are so entangled that every "domain" would import every other one — in that case
domain folders are a fiction and layered is more honest. If unsure, ask the user one
question about expected size; when in doubt, pick domain-driven (migrating layered→domain
later is a low-risk mechanical refactor, the reverse is rare).

## Workflow

1. **Clarify briefly.** Ask only what you can't infer: project/service name, and whether
   it needs background tasks (Celery + Redis). Don't over-ask — sensible defaults below.
2. **Read the conventions.** Load `references/structure.md` for the full layout and
   `references/domain-template.md` for the per-domain file templates before writing code.
3. **Generate the skeleton.** Create `core/`, `api/v1/`, `shared/`, one example domain,
   `alembic/` (at repo root, NOT inside `app/`), `tests/`, and the tooling files from
   `assets/templates/`.
4. **Wire it up.** Each domain exposes `router`; `app/api/v1/router.py` aggregates them;
   `app/main.py` mounts the v1 router under `/api/v1` and exposes `/health`.
5. **Verify it boots.** Generate at least a `/health` test with `httpx.AsyncClient` and,
   if the environment allows, run it. A scaffold that doesn't import is worthless.

When the user asks to **add a domain** to an existing project, skip the skeleton: detect
the existing layout, then stamp out a new domain package mirroring `references/domain-template.md`
and register its router in the v1 aggregator. Match the existing style (sync vs async,
import prefix) rather than imposing this skill's defaults on their codebase.

## Non-negotiable conventions

These are the defaults that make the output consistent. Deviate only if the user's
existing code already does otherwise.

1. **Python 3.12+**, dependencies managed with `uv`, lint/format with `ruff` (line length 100).
2. **Async all the way**: `asyncpg` + async SQLAlchemy session. Use sync (`psycopg2`) only
   if the user explicitly asks or the workload is pure simple CRUD and they prefer it.
3. **`Settings` via `pydantic-settings`** in `app/core/config.py`. Never scatter `os.getenv`.
4. **Absolute imports with the `app.` prefix** (`from app.incidents import service`), never
   bare `from services import ...`. `app/` is the package root.
5. **API versioned from day one** under `/api/v1`. Routers declare their own `prefix`/`tags`;
   versioning lives only in the aggregator/mount, not inside each router.
6. **Alembic at the repository root**, async-aware `env.py`.
7. **One shared `BaseService`/`BaseRepository`** in `app/shared/` for generic CRUD, subclassed
   per domain — keep the per-domain service thin.
8. **Entrypoint declared in `pyproject.toml`** (`[tool.fastapi] entrypoint = "app.main:app"`)
   so tooling (VS Code extension, `fastapi` CLI) finds the app without a hardcoded path.

## Target layout (summary)

```
app/
├── main.py                 # FastAPI() + mount /api/v1 + /health
├── core/                   # config, database, logger — infra, no business logic
├── api/
│   ├── deps.py             # shared deps: get_db, pagination, auth…
│   └── v1/router.py        # aggregates every domain router
├── shared/                 # base_model, base_service, base_repository
├── incidents/              # ← one domain = one package (example)
│   ├── router.py  schemas.py  models.py  service.py  repository.py  exceptions.py
│   └── dependencies.py     # domain-specific deps (optional)
└── users/                  # another domain, same shape
alembic/                    # ← at repo root, NOT under app/
tests/
pyproject.toml  docker-compose.yml  Dockerfile  Makefile  .env.example
```

See `references/structure.md` for the annotated version and the rationale per folder.

## Tooling files

Copy and adapt from `assets/templates/`:
- `pyproject.toml.template` — uv deps, ruff config, `[tool.fastapi]` entrypoint
- `Dockerfile.template`, `docker-compose.yml.template` — uv-based image + Postgres with healthcheck
- `Makefile.template` — up / down / migrate / test / lint shortcuts
- `env.example.template` — Postgres + app settings
- `alembic_env.py.template` — async-aware Alembic `env.py`

Substitute `{{project_name}}`, `{{module_name}}` and `{{example_domain}}` placeholders.

## Example domains in the seed

Generate ONE realistic example domain so the user has a working reference to copy, not an
empty skeleton. Default to a generic `items` domain, but if the conversation reveals the
real subject (e.g. an incident-management service), name it accordingly (`incidents`) and
give it plausible fields. The example must be fully wired and pass the health/CRUD test.
