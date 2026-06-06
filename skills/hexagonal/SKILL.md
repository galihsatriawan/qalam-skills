---
name: hexagonal
description: Hexagonal Architecture (Ports & Adapters) patterns. Use when designing service boundaries, structuring I/O adapters, or reviewing port/adapter separation.
category: pattern
tags: [hexagonal, ports-and-adapters, clean-architecture]
version: 1.0.0
---

# Hexagonal Architecture Skill

## Core Concept

The application lives at the center. All I/O goes through explicitly defined ports:

```
             [HTTP adapter]  [gRPC adapter]
                    ↓               ↓
           ┌────── PRIMARY PORTS (driving) ──────┐
           │                                      │
           │         APPLICATION CORE             │
           │   (use cases + domain logic)         │
           │                                      │
           └────── SECONDARY PORTS (driven) ──────┘
                    ↓               ↓
            [DB adapter]    [Message adapter]
```

- **Primary ports** (driving): how the outside world calls the app (HTTP, gRPC, CLI, tests)
- **Secondary ports** (driven): how the app calls the outside world (DB, cache, email, queue)

## Port Naming Convention

```go
// Primary port — called BY adapter
type UserService interface {
    CreateUser(ctx context.Context, cmd CreateUserCommand) (*User, error)
    GetUser(ctx context.Context, id string) (*User, error)
}

// Secondary port — called BY use case
type UserStore interface {
    FindByID(ctx context.Context, id string) (*User, error)
    Save(ctx context.Context, user *User) error
}

type EventBus interface {
    Publish(ctx context.Context, event DomainEvent) error
}
```

## Directory Layout

```
internal/
  core/
    domain/         — entities, value objects
    ports/          — all interface definitions
    services/       — use case implementations
  adapters/
    primary/
      http/         — HTTP handlers (driving adapter)
      grpc/         — gRPC server (driving adapter)
    secondary/
      postgres/     — DB implementation
      redis/        — cache implementation
      kafka/        — event bus implementation
```

## Key Benefit

Each adapter can be swapped independently:
- Replace `postgres/` with `mongo/` without touching core
- Test core with in-memory adapters — no DB, no HTTP server needed
- Run same core with HTTP in prod, with CLI in scripts, with test client in tests
