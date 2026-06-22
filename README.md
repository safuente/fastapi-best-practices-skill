# fastapi-best-practices-skill

A [Claude Code Agent Skill](https://code.claude.com/docs/en/skills) that scaffolds
**FastAPI** projects (and adds new domains to existing ones) following a
**domain-driven, vertical-slice** layout with modern Python tooling.

Each business domain (`users`, `incidents`, `orders`…) is a self-contained package with
its own router, schemas, models, service and repository — so editing a feature means
touching one folder, not four.

## What it generates

- **Domain-driven structure**: one package per domain, not one folder per file type.
- **Async all the way**: `asyncpg` + async SQLAlchemy 2.0.
- **`pydantic-settings`** for configuration (no scattered `os.getenv`).
- **Versioned API** (`/api/v1`) from day one, with versioning only in the aggregator.
- **Absolute imports** with the `app.` prefix.
- **Alembic** at the repo root with an async-aware `env.py`.
- Shared generic `BaseRepository` / `BaseService` in `app/shared/`.
- Tooling: **uv**, **ruff** (line length 100), Docker + Compose with a Postgres
  healthcheck, a `Makefile`, and a `/health` test with `httpx.AsyncClient`.

It also knows when to fall back to a flat **layered** layout (trivial services or entangled
domains) and, when extending an existing project, mirrors that project's conventions
(sync vs async, import prefix) instead of imposing its own.

## Install

Clone straight into your personal skills directory (the folder name **must** stay
`fastapi-best-practices-skill` so it matches the `name` field in `SKILL.md`):

```bash
git clone https://github.com/safuente/fastapi-best-practices-skill.git \
  ~/.claude/skills/fastapi-best-practices-skill
```

Project-scoped instead (shared with a team via git)? Put it under the repo's
`.claude/skills/` directory the same way.

> Adding/editing a skill inside an existing `~/.claude/skills/` is picked up live.
> Creating that top-level `skills/` directory for the first time needs a Claude Code restart.

## Use

Just describe the task; Claude activates the skill automatically:

```
> create a FastAPI microservice for incident management
> add a notifications domain to this project
```

Or invoke it explicitly with `/fastapi-best-practices-skill`.

## Repository layout

```
.
├── SKILL.md                          # the skill (frontmatter + workflow)
├── references/
│   ├── structure.md                  # annotated target layout + rationale
│   └── domain-template.md            # copy-ready code for every layer
└── assets/templates/                 # tooling templates (pyproject, Docker, Alembic…)
```

`references/` and `assets/` use progressive disclosure: Claude loads them only when
needed, so they cost nothing in context until the skill actually fires.

## License

MIT — see [LICENSE](LICENSE).
