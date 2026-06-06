---
name: fastapi
description: FastAPI framework conventions for Python services. Use when building Python REST APIs with FastAPI, writing Pydantic schemas, or structuring async Python services.
category: framework
tags: [fastapi, python, pydantic, async]
version: 1.0.0
---

# FastAPI Skill

## App Structure

```python
# main.py
from fastapi import FastAPI
from app.api.v1 import users, orders

def create_app() -> FastAPI:
    app = FastAPI(title="Service", version="1.0.0")
    app.include_router(users.router, prefix="/v1/users", tags=["users"])
    app.include_router(orders.router, prefix="/v1/orders", tags=["orders"])
    return app
```

## Router Pattern

```python
# api/v1/users.py
from fastapi import APIRouter, Depends, HTTPException, status

router = APIRouter()

@router.post("", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    cmd: CreateUserRequest,
    use_case: CreateUserUseCase = Depends(get_create_user_use_case),
) -> UserResponse:
    try:
        user = await use_case.execute(cmd)
        return UserResponse.from_domain(user)
    except DomainValidationError as e:
        raise HTTPException(status_code=422, detail=str(e))
    except DuplicateError as e:
        raise HTTPException(status_code=409, detail=str(e))
```

## Pydantic Schemas (separate from domain)

```python
class CreateUserRequest(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    email: EmailStr

class UserResponse(BaseModel):
    id: str
    name: str
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)

    @classmethod
    def from_domain(cls, user: User) -> "UserResponse":
        return cls(id=str(user.id), name=user.name, created_at=user.created_at)
```

## Middleware

```python
from fastapi.middleware.cors import CORSMiddleware
import uuid

@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

## Background Tasks

```python
@router.post("/notifications")
async def send(
    payload: NotificationPayload,
    background_tasks: BackgroundTasks,
) -> dict:
    background_tasks.add_task(notification_service.send, payload)
    return {"status": "queued"}
```

## Testing

```python
# No running server needed
@pytest.fixture
def client():
    with TestClient(app) as c:
        yield c

def test_create_user(client):
    resp = client.post("/v1/users", json={"name": "Alice", "email": "a@b.com"})
    assert resp.status_code == 201
```
