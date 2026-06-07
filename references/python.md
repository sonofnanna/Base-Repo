# references/python.md — Python One-Shot Reference

> **Scope:** Python 3.10+ applications using FastAPI or Flask, with pip and virtual environments or Poetry for dependency management. Covers conventions, patterns, pitfalls, and testing setup as used in this framework.
> **Not covered:** Data science / ML workflows, database-specific patterns (see `postgres.md`), or deployment configuration.
> **Sources:** [Python docs](https://docs.python.org/3/), [FastAPI docs](https://fastapi.tiangolo.com/), [Flask docs](https://flask.palletsprojects.com/)

---

## Project structure

```
src/
├── main.py              ← App entry point / ASGI app instance
├── config.py            ← Settings from environment variables (Pydantic BaseSettings)
├── routers/
│   └── [resource].py    ← Route definitions only
├── controllers/
│   └── [resource].py    ← Request handling, input validation (optional layer for complex apps)
├── services/
│   └── [resource].py    ← Business logic — no HTTP knowledge
├── models/
│   └── [resource].py    ← ORM models / data access
├── schemas/
│   └── [resource].py    ← Pydantic schemas for request/response validation
├── middleware/
│   └── [concern].py     ← Auth, logging, error handling
└── utils/
    └── [helper].py      ← Pure functions, no side effects
tests/
├── unit/
├── integration/
└── conftest.py          ← Shared fixtures
```

---

## Configuration

Use Pydantic `BaseSettings` (FastAPI) or `python-decouple`/`os.environ` (Flask). Never hardcode values.

```python
# config.py (FastAPI / Pydantic v2)
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str          # required — Pydantic raises on missing
    jwt_secret: str            # required
    jwt_expires_hours: int = 1
    debug: bool = False

    class Config:
        env_file = ".env"      # development only; production uses real env vars

settings = Settings()
```

Fail fast on missing required settings — Pydantic raises `ValidationError` at import time if required fields are absent with no default.

---

## Error handling

Define a base exception class and register handlers at the app level. Never swallow exceptions silently.

```python
# FastAPI example
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

class AppError(Exception):
    def __init__(self, message: str, status_code: int = 500, expose: bool = False):
        self.message = message
        self.status_code = status_code
        self.expose = expose  # True = safe to send to client

app = FastAPI()

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    client_message = exc.message if exc.expose else "Internal server error"
    # always log the full error server-side
    logger.error("AppError", message=exc.message, status=exc.status_code, path=request.url.path)
    return JSONResponse(status_code=exc.status_code, content={"error": client_message})
```

Use HTTP exceptions for simple cases:

```python
from fastapi import HTTPException
raise HTTPException(status_code=404, detail="User not found")
```

---

## Logging

Use structured logging. Never use bare `print()` in production code.

```python
# utils/logger.py — using structlog (recommended) or stdlib
import structlog

logger = structlog.get_logger()

# Usage
logger.info("user_created", user_id=user.id, email=user.email)
logger.error("payment_failed", order_id=order_id, reason=str(exc))
```

Standard fields in every log event: `level`, `event`, `timestamp`. Add `request_id`, `user_id` via context binding for request-scoped logs.

---

## Input validation

FastAPI handles validation automatically via Pydantic schemas. Define schemas explicitly — never accept raw `dict`.

```python
# schemas/users.py
from pydantic import BaseModel, EmailStr, Field

class CreateUserRequest(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)
    name: str = Field(min_length=1, max_length=100)

class UserResponse(BaseModel):
    id: int
    email: str
    name: str

    model_config = {"from_attributes": True}  # allows ORM model input

# routers/users.py
@router.post("/users", response_model=UserResponse, status_code=201)
async def create_user(data: CreateUserRequest, service: UserService = Depends(get_user_service)):
    return await service.create(data)
```

FastAPI returns 422 Unprocessable Entity automatically for schema violations — no manual validation code needed.

---

## Authentication

```python
# middleware/auth.py (FastAPI dependency)
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
import jwt

security = HTTPBearer()

async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    try:
        payload = jwt.decode(credentials.credentials, settings.jwt_secret, algorithms=["HS256"])
        return payload
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Unauthorised")

# Usage in routes
@router.get("/profile")
async def get_profile(current_user = Depends(get_current_user)):
    ...
```

---

## Dependency management

**With pip:**
- Use a virtual environment for every project: `python -m venv .venv`
- Pin exact versions in `requirements.txt` (use `pip freeze > requirements.txt`)
- Separate `requirements-dev.txt` for test/lint tools
- Run `pip audit` before committing new dependencies

**With Poetry:**
- `pyproject.toml` is the source of truth; `poetry.lock` is committed
- Use `poetry add --group dev pytest pytest-asyncio` for dev dependencies
- Never manually edit `poetry.lock`

---

## Testing setup

Use `pytest`. For async code (FastAPI), add `pytest-asyncio`.

```python
# pyproject.toml or pytest.ini
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from src.main import app
from src.database import get_db, Base, engine

@pytest.fixture(scope="session")
def client():
    Base.metadata.create_all(bind=engine)  # test DB migrations
    yield TestClient(app)
    Base.metadata.drop_all(bind=engine)

@pytest.fixture(autouse=True)
def reset_db(client):
    yield
    # truncate tables between tests
    with engine.connect() as conn:
        for table in reversed(Base.metadata.sorted_tables):
            conn.execute(table.delete())
        conn.commit()
```

**Unit tests:** Test services with mocked repositories. Do not test routes in unit tests.

**Integration tests:** Test routes end-to-end with `TestClient` against a real test database. Assert on HTTP status codes and response body shape.

---

## Type hints

Use type hints everywhere. They are documentation, catch bugs, and power FastAPI's validation.

```python
# Good
async def find_user(user_id: int) -> User | None:
    ...

# Bad
async def find_user(user_id):
    ...
```

Run `mypy` in CI. Configure it in `pyproject.toml`:

```toml
[tool.mypy]
strict = true
ignore_missing_imports = true
```

---

## Common pitfalls

| Pitfall | Fix |
|---|---|
| Mutable default arguments (`def f(items=[])`) | Use `None` as default, assign inside: `if items is None: items = []` |
| `print()` in production | Use structured logger |
| Catching bare `except Exception` and swallowing | Log and re-raise, or raise `AppError` |
| Storing state in module-level globals | Use dependency injection (FastAPI `Depends`) |
| Missing `await` on async calls | Type checker catches this; run mypy |
| `requirements.txt` with unpinned versions | Always pin (`==`, not `>=`) |
| Business logic in route handlers | Route → schema validation → service → model; never skip layers |
| Synchronous DB calls in async endpoints | Use async ORM (`SQLAlchemy async`, `databases`, `tortoise-orm`) |
