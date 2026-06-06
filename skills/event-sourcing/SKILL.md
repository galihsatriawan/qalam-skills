---
name: event-sourcing
description: Event Sourcing patterns for audit trails and state reconstruction. Use when designing append-only event stores, rebuilding aggregate state, or implementing temporal queries.
category: pattern
tags: [event-sourcing, events, aggregate, cqrs]
version: 1.0.0
---

# Event Sourcing Skill

## Core Concept

Instead of storing current state, store the sequence of events that led to it. Current state = replay of all events.

```
Events: [AccountOpened, MoneyDeposited(100), MoneyWithdrawn(30), MoneyDeposited(50)]
State:  Balance = 120
```

## Aggregate Pattern

```go
type Account struct {
    id      string
    balance int64
    version int
    changes []DomainEvent  // uncommitted events
}

// Apply mutates state; used for both new events and replay
func (a *Account) Apply(event DomainEvent) {
    switch e := event.(type) {
    case AccountOpened:
        a.id = e.AccountID
        a.balance = 0
    case MoneyDeposited:
        a.balance += e.Amount
    case MoneyWithdrawn:
        a.balance -= e.Amount
    }
    a.version++
}

// Command handler raises events, applies them
func (a *Account) Deposit(amount int64) error {
    if amount <= 0 {
        return ErrInvalidAmount
    }
    event := MoneyDeposited{AccountID: a.id, Amount: amount, At: time.Now()}
    a.Apply(event)
    a.changes = append(a.changes, event)
    return nil
}

// Rebuild from event history
func RehydrateAccount(events []DomainEvent) *Account {
    a := &Account{}
    for _, e := range events {
        a.Apply(e)
    }
    a.changes = nil
    return a
}
```

## Event Store Interface

```go
type EventStore interface {
    // Append events with optimistic concurrency (expectedVersion)
    Append(ctx context.Context, streamID string, events []DomainEvent, expectedVersion int) error
    // Load all events for an aggregate
    Load(ctx context.Context, streamID string) ([]DomainEvent, error)
    // Subscribe to new events (for projections)
    Subscribe(ctx context.Context, handler func(DomainEvent)) error
}
```

## Projections (Read Models)

```go
// Projection subscribes to events and builds a read-optimized view
type AccountBalanceProjection struct {
    db *sql.DB
}

func (p *AccountBalanceProjection) On(event DomainEvent) {
    switch e := event.(type) {
    case MoneyDeposited:
        p.db.Exec(`UPDATE balances SET amount = amount + $1 WHERE id = $2`, e.Amount, e.AccountID)
    case MoneyWithdrawn:
        p.db.Exec(`UPDATE balances SET amount = amount - $1 WHERE id = $2`, e.Amount, e.AccountID)
    }
}
```

## Key Practices

- Events are **immutable** — never modify historical events
- Event names are past tense: `UserCreated`, `OrderShipped`, not `CreateUser`
- Include `occurred_at` timestamp and `version` in every event
- Use optimistic concurrency (`expectedVersion`) to prevent lost updates
- Snapshots: periodically checkpoint aggregate state to avoid replaying 10k+ events

## When to Use Event Sourcing

✅ Need full audit trail by requirement (financial, compliance)  
✅ Temporal queries ("what was the state at T?")  
✅ Complex business workflows with many state transitions  
✅ Debug production issues by replaying events  

❌ Simple CRUD — dramatically increases complexity without benefit
