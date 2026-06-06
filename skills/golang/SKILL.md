---
name: golang
description: Go language patterns, idioms, and conventions for microservices. Use when writing Go services, reviewing Go code, or designing Go-based system architecture.
category: lang
tags: [go, golang, microservice, concurrency]
version: 1.0.0
---

# Go Skill

## Project Layout

Follow the standard Go project layout:
```
cmd/<service>/main.go     — binary entrypoint, only wires deps
internal/                 — private packages (not importable externally)
  domain/                 — entities, value objects, repository interfaces
  usecase/                — application logic, one file per use case
  handler/                — HTTP/gRPC handlers, translate request→usecase
  repository/             — DB/cache implementations
pkg/                      — shared libraries across services
```

## Error Handling

- Always wrap errors with context: `fmt.Errorf("creating user: %w", err)`
- Define sentinel errors in domain layer: `var ErrNotFound = errors.New("not found")`
- Use `errors.Is` / `errors.As` at handler layer, never deep inside domain
- Never swallow errors with `_`; if truly ignorable, write a comment explaining why

## Concurrency

- Prefer `errgroup.WithContext` over raw goroutines for parallel work with cancellation
- Always pass `context.Context` as the first parameter of every function that does I/O
- Cancel contexts on function return: `defer cancel()`
- Use `sync.Once` for lazy initialization, not `init()`
- Avoid global mutable state; inject dependencies

## Interface Design

- Keep interfaces small (1–3 methods); prefer many small interfaces over one fat one
- Define interfaces at the consumer site, not the producer
- Use `interface{}` (or `any`) only at system boundaries (JSON unmarshaling, middleware)

## Testing

- Table-driven tests with `t.Run(name, func(t *testing.T) {...})`
- Use `testify/require` for fatal assertions, `testify/assert` for non-fatal
- Integration tests go in `_test` package suffix; use `//go:build integration` tag
- Mock with `testify/mock` or `gomock`; generate mocks, don't write by hand

## Common Patterns

```go
// Repository interface (domain layer)
type UserRepository interface {
    FindByID(ctx context.Context, id uuid.UUID) (*User, error)
    Save(ctx context.Context, u *User) error
}

// Use case (depends only on interfaces)
type CreateUserUseCase struct {
    repo   UserRepository
    events EventPublisher
}

func (uc *CreateUserUseCase) Execute(ctx context.Context, cmd CreateUserCmd) (*User, error) {
    if err := cmd.Validate(); err != nil {
        return nil, fmt.Errorf("invalid command: %w", err)
    }
    u := domain.NewUser(cmd.Name, cmd.Email)
    if err := uc.repo.Save(ctx, u); err != nil {
        return nil, fmt.Errorf("saving user: %w", err)
    }
    uc.events.Publish(UserCreatedEvent{ID: u.ID})
    return u, nil
}
```

## Dependency Injection

- Wire dependencies in `main.go` manually (prefer explicit wiring over DI frameworks)
- For large services, use `google/wire` or `uber-go/fx`
- Constructor pattern: `func NewService(repo Repository, cfg Config) *Service`

## Performance

- Profile before optimizing; use `pprof`
- Prefer `[]byte` over `string` for hot paths
- Reuse buffers with `sync.Pool`
- Use `strings.Builder` for string concatenation in loops

## Logging

- Use `slog` (Go 1.21+) or `uber-go/zap` for structured logging
- Always include `request_id`, `service`, `trace_id` in log context
- Log at entry/exit of use cases, not inside domain methods
