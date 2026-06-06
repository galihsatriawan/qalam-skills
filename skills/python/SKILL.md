---
name: python
description: Python patterns and conventions for backend services. Use when writing Python APIs, async services, or data pipelines with FastAPI/Pydantic.
category: lang
tags: [python, fastapi, pydantic, asyncio]
version: 1.0.0
---

# Python Skill

## Project Layout

```
src/<package>/
  domain/          — pure dataclasses/Pydantic models, no I/O
  use_cases/       — one module per use case
  repositories/    — abstract base + implementations
  api/             — FastAPI routers, request/response schemas
  config.py        — Settings via pydantic-settings
  main.py          — app factory
tests/
  unit/
  integration/
```

## Type Annotations

- Always annotate function signatures
- Use `list[str]` over `List[str]` (Python 3.10+)
- `Optional[X]` → `X | None` for clarity

## Pydantic Models

```python
from pydantic import BaseModel, Field, field_validator

class CreateUserRequest(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    email: str

    @field_validator("email")
    @classmethod
    def validate_email(cls, v: str) -> str:
        if "@" not in v:
            raise ValueError("invalid email")
        return v.lower()
```

- `model_config = ConfigDict(frozen=True)` for value objects
- Separate request models from domain models; never expose domain internals in API schema

## Error Handling

```python
class DomainError(Exception): pass
class NotFoundError(DomainError): pass
class ValidationError(DomainError): pass
```

- Catch at the router layer; convert to HTTP responses
- Never raise generic `Exception`; always a specific subclass

## Async

- Use `async def` for all I/O operations (DB, HTTP, cache)
- `asyncio.gather()` for parallel independent tasks
- Avoid `time.sleep()` inside async; use `asyncio.sleep()`

## Dependency Injection (FastAPI)

```python
@router.post("/users")
async def create_user(
    cmd: CreateUserRequest,
    repo: UserRepository = Depends(get_user_repo),
) -> UserResponse:
    ...
```

## Testing

- `pytest` + `pytest-asyncio` for async tests
- `httpx.AsyncClient` for FastAPI integration tests (no running server needed)

```python
@pytest.mark.asyncio
async def test_create_user():
    async with AsyncClient(app=app, base_url="http://test") as client:
        resp = await client.post("/users", json={"name": "Alice", "email": "a@b.com"})
    assert resp.status_code == 201
```

## Configuration

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://localhost:6379"
    debug: bool = False
    model_config = ConfigDict(env_file=".env")
```

## Logging

- Use `structlog` for structured logging; configure JSON output in production
- Never use `print()` in service code

## Tooling

- `ruff` for linting + formatting; `mypy` for type checking in CI
- `pyproject.toml` for dependency management
