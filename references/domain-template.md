# Domain templates

Copy-ready code for the core infra and a single domain. Replace `incidents` with the real
domain name. All imports use the `app.` prefix; everything is async.

---

## `app/core/config.py`

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    app_name: str = "{{project_name}}"
    debug: bool = False

    postgres_user: str
    postgres_password: str
    postgres_db: str
    postgres_host: str = "db"
    postgres_port: int = 5432

    @property
    def database_url(self) -> str:
        return (
            f"postgresql+asyncpg://{self.postgres_user}:{self.postgres_password}"
            f"@{self.postgres_host}:{self.postgres_port}/{self.postgres_db}"
        )


@lru_cache
def get_settings() -> Settings:
    return Settings()


settings = get_settings()
```

---

## `app/core/database.py`

```python
from collections.abc import AsyncGenerator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from app.core.config import settings

engine = create_async_engine(settings.database_url, pool_pre_ping=True, future=True)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False, class_=AsyncSession)


async def get_session() -> AsyncGenerator[AsyncSession]:
    async with AsyncSessionLocal() as session:
        yield session
```

---

## `app/api/deps.py`

```python
from collections.abc import AsyncGenerator
from typing import Annotated

from fastapi import Depends, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.database import get_session


async def get_db() -> AsyncGenerator[AsyncSession]:
    async for session in get_session():
        yield session


DbSession = Annotated[AsyncSession, Depends(get_db)]


class Pagination:
    def __init__(
        self,
        limit: int = Query(50, ge=1, le=200),
        offset: int = Query(0, ge=0),
    ) -> None:
        self.limit = limit
        self.offset = offset


PaginationDep = Annotated[Pagination, Depends(Pagination)]
```

---

## `app/shared/base_model.py`

```python
from datetime import datetime

from sqlalchemy import func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(
        server_default=func.now(), onupdate=func.now()
    )
```

---

## `app/shared/base_repository.py`

```python
from typing import Generic, TypeVar

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.shared.base_model import Base

ModelT = TypeVar("ModelT", bound=Base)


class BaseRepository(Generic[ModelT]):
    model: type[ModelT]

    def __init__(self, db: AsyncSession) -> None:
        self.db = db

    async def get(self, id_: int) -> ModelT | None:
        return await self.db.get(self.model, id_)

    async def list(self, limit: int = 50, offset: int = 0) -> list[ModelT]:
        result = await self.db.execute(select(self.model).limit(limit).offset(offset))
        return list(result.scalars().all())

    async def create(self, obj: ModelT) -> ModelT:
        self.db.add(obj)
        await self.db.commit()
        await self.db.refresh(obj)
        return obj

    async def delete(self, obj: ModelT) -> None:
        await self.db.delete(obj)
        await self.db.commit()
```

---

## `app/shared/base_service.py`

```python
from app.shared.base_repository import BaseRepository


class BaseService:
    """Thin orchestration layer. Subclass per domain and add real business rules."""

    def __init__(self, repository: BaseRepository) -> None:
        self.repository = repository
```

---

## A domain: `app/incidents/`

### `models.py`

```python
from sqlalchemy.orm import Mapped, mapped_column

from app.shared.base_model import Base, TimestampMixin


class Incident(Base, TimestampMixin):
    __tablename__ = "incidents"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(index=True)
    description: Mapped[str | None] = mapped_column(default=None)
    status: Mapped[str] = mapped_column(default="open")
```

### `schemas.py`

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict


class IncidentBase(BaseModel):
    title: str
    description: str | None = None


class IncidentCreate(IncidentBase):
    pass


class IncidentUpdate(BaseModel):
    title: str | None = None
    description: str | None = None
    status: str | None = None


class IncidentRead(IncidentBase):
    model_config = ConfigDict(from_attributes=True)

    id: int
    status: str
    created_at: datetime
```

### `repository.py`

```python
from app.incidents.models import Incident
from app.shared.base_repository import BaseRepository


class IncidentRepository(BaseRepository[Incident]):
    model = Incident
```

### `service.py`

```python
from app.incidents.models import Incident
from app.incidents.repository import IncidentRepository
from app.incidents.schemas import IncidentCreate


class IncidentService:
    def __init__(self, repository: IncidentRepository) -> None:
        self.repository = repository

    async def list(self, limit: int, offset: int) -> list[Incident]:
        return await self.repository.list(limit=limit, offset=offset)

    async def get(self, incident_id: int) -> Incident | None:
        return await self.repository.get(incident_id)

    async def create(self, data: IncidentCreate) -> Incident:
        return await self.repository.create(Incident(**data.model_dump()))
```

### `dependencies.py`

```python
from app.api.deps import DbSession
from app.incidents.repository import IncidentRepository
from app.incidents.service import IncidentService


def get_incident_service(db: DbSession) -> IncidentService:
    return IncidentService(IncidentRepository(db))
```

### `router.py`

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status

from app.api.deps import PaginationDep
from app.incidents.dependencies import get_incident_service
from app.incidents.schemas import IncidentCreate, IncidentRead
from app.incidents.service import IncidentService

router = APIRouter(prefix="/incidents", tags=["incidents"])

ServiceDep = Annotated[IncidentService, Depends(get_incident_service)]


@router.get("", response_model=list[IncidentRead])
async def list_incidents(service: ServiceDep, page: PaginationDep):
    return await service.list(limit=page.limit, offset=page.offset)


@router.get("/{incident_id}", response_model=IncidentRead)
async def get_incident(incident_id: int, service: ServiceDep):
    incident = await service.get(incident_id)
    if incident is None:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Incident not found")
    return incident


@router.post("", response_model=IncidentRead, status_code=status.HTTP_201_CREATED)
async def create_incident(data: IncidentCreate, service: ServiceDep):
    return await service.create(data)
```

---

## `app/api/v1/router.py`  (the assembler)

```python
from fastapi import APIRouter

from app.incidents.router import router as incidents_router

api_router = APIRouter()
api_router.include_router(incidents_router)
# add more domains here: api_router.include_router(users_router)
```

---

## `app/main.py`

```python
from fastapi import FastAPI

from app.api.v1.router import api_router
from app.core.config import settings

app = FastAPI(title=settings.app_name)
app.include_router(api_router, prefix="/api/v1")


@app.get("/health", tags=["health"])
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

---

## `tests/conftest.py`  (async client + health is the minimum)

```python
import pytest
from httpx import ASGITransport, AsyncClient

from app.main import app


@pytest.fixture
async def client():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac
```

```python
# tests/test_health.py
import pytest


@pytest.mark.asyncio
async def test_health(client):
    resp = await client.get("/health")
    assert resp.status_code == 200
    assert resp.json() == {"status": "ok"}
```

## Adding a new domain (checklist)

1. `mkdir app/<domain>` with `__init__.py`.
2. Create `models.py`, `schemas.py`, `repository.py`, `service.py`, `dependencies.py`,
   `router.py` mirroring the templates above.
3. Register it in `app/api/v1/router.py` with one `include_router` line.
4. `make migrate msg="add <domain> table"` → `make exec-migration`.
5. Add `tests/<domain>/test_router.py`.
