---
name: cqrs
description: CQRS (Command Query Responsibility Segregation) patterns. Use when separating read and write models, designing command handlers, or scaling reads independently from writes.
category: pattern
tags: [cqrs, command, query, event-sourcing]
version: 1.0.0
---

# CQRS Skill

## Core Principle

Separate the model used to update data (Commands) from the model used to read data (Queries). They can live in the same process or be split into separate services depending on scale needs.

## Command Side

```go
// Command — intent to change state
type CreateOrderCommand struct {
    CustomerID string
    Items      []OrderItem
}

// Command handler — validates, executes, emits events
type CreateOrderHandler struct {
    orders OrderRepository
    events EventBus
}

func (h *CreateOrderHandler) Handle(ctx context.Context, cmd CreateOrderCommand) (string, error) {
    order, err := domain.NewOrder(cmd.CustomerID, cmd.Items)
    if err != nil {
        return "", fmt.Errorf("invalid order: %w", err)
    }
    if err := h.orders.Save(ctx, order); err != nil {
        return "", fmt.Errorf("saving order: %w", err)
    }
    h.events.Publish(ctx, OrderCreatedEvent{OrderID: order.ID, At: time.Now()})
    return order.ID, nil
}
```

## Query Side

```go
// Query — read-only, returns a view model (not the domain entity)
type GetOrderSummaryQuery struct {
    OrderID string
}

type OrderSummaryView struct {
    ID         string
    Status     string
    TotalItems int
    TotalPrice float64
    CustomerName string
}

// Query handler — hits read replica or materialized view
type GetOrderSummaryHandler struct {
    db *sql.DB
}

func (h *GetOrderSummaryHandler) Handle(ctx context.Context, q GetOrderSummaryQuery) (*OrderSummaryView, error) {
    // Direct SQL query on read-optimized view
    row := h.db.QueryRowContext(ctx, `SELECT ... FROM order_summaries WHERE id = $1`, q.OrderID)
    // ...
}
```

## Dispatcher / Bus

```go
type CommandBus interface {
    Dispatch(ctx context.Context, cmd any) (any, error)
}

type QueryBus interface {
    Ask(ctx context.Context, query any) (any, error)
}
```

## Read Model Synchronization

- Subscribe to domain events → update read models / materialized views
- Use eventual consistency — read model may lag by milliseconds
- Keep read models denormalized for query performance; they're cheap to rebuild

## When to Use CQRS

✅ High read/write ratio asymmetry  
✅ Read model needs different shape than write model  
✅ Need to scale reads independently  
✅ Combined with Event Sourcing  

❌ Simple CRUD with no complex read requirements — overkill
