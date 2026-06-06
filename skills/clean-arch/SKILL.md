---
name: clean-arch
description: Clean Architecture patterns for service design. Use when structuring a new service, reviewing layer separation, or designing dependency boundaries.
category: pattern
tags: [clean-architecture, ddd, layered, dependency-inversion]
version: 1.0.0
---

# Clean Architecture Skill

## Layer Boundaries

```
Entities (Domain)          — business rules, no framework deps
    ↑
Use Cases (Application)    — orchestrate entities, define ports
    ↑
Interface Adapters         — controllers, presenters, gateways (implement ports)
    ↑
Frameworks & Drivers       — DB, HTTP, message queue, external APIs
```

**The Dependency Rule:** source code dependencies must point inward only. Domain knows nothing about use cases; use cases know nothing about frameworks.

## Project Layout

```
domain/
  user.go              — User entity + domain rules
  user_repository.go   — Repository interface (PORT, not impl)
  events.go            — Domain events

application/
  create_user.go       — CreateUserUseCase struct + Execute method
  create_user_test.go  — unit tests with fake repo

infrastructure/
  postgres_user_repo.go — implements domain.UserRepository
  http_handler.go       — gin/fiber/express handler

config/
  wire.go               — dependency wiring (main-like, but not main)

cmd/
  main.go               — bootstrap only
```

## Use Case Structure

```go
// Application layer — depends only on domain interfaces
type CreateUserUseCase struct {
    repo   domain.UserRepository  // interface, not concrete
    events domain.EventPublisher  // interface
    clock  domain.Clock           // interface (for testability)
}

func (uc *CreateUserUseCase) Execute(ctx context.Context, cmd CreateUserCommand) (*domain.User, error) {
    existing, _ := uc.repo.FindByEmail(ctx, cmd.Email)
    if existing != nil {
        return nil, domain.ErrDuplicateEmail
    }
    user := domain.NewUser(cmd.Name, cmd.Email, uc.clock.Now())
    if err := uc.repo.Save(ctx, user); err != nil {
        return nil, fmt.Errorf("saving user: %w", err)
    }
    uc.events.Publish(domain.UserCreated{ID: user.ID, At: user.CreatedAt})
    return user, nil
}
```

## Ports & Adapters

- **Port** = interface defined in use case / domain layer
- **Adapter** = concrete implementation in infrastructure layer

```
Port:    domain.UserRepository
Adapter: infrastructure.PostgresUserRepository
         infrastructure.InMemoryUserRepository (for tests)
```

## Testing Strategy

- Domain entities: pure unit tests, no mocks needed
- Use cases: unit tests with fake/in-memory adapters
- Adapters: integration tests with real DB (Testcontainers or local)
- HTTP handlers: integration tests via test HTTP client
- Never test across layers together unless it's an E2E test
