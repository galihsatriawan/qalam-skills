---
name: ddd
description: Domain-Driven Design tactical patterns. Use when modeling complex domains, designing aggregates, or defining bounded contexts.
category: pattern
tags: [ddd, domain, aggregate, bounded-context]
version: 1.0.0
---

# Domain-Driven Design Skill

## Tactical Patterns

### Entity vs Value Object

```go
// Entity — has identity, mutable over time
type User struct {
    ID        UserID    // identity
    Name      string
    Email     Email     // value object
    CreatedAt time.Time
}

// Value Object — defined by attributes, immutable, no identity
type Email struct {
    value string
}
func NewEmail(s string) (Email, error) {
    if !strings.Contains(s, "@") {
        return Email{}, errors.New("invalid email")
    }
    return Email{value: strings.ToLower(s)}, nil
}
func (e Email) String() string { return e.value }
```

### Aggregate

```go
// Aggregate root — transaction boundary; access internals only through root
type Order struct {
    id       OrderID
    items    []OrderItem    // child entities
    status   OrderStatus
    changes  []DomainEvent
}

// Never expose mutable access to child collections
func (o *Order) AddItem(productID string, qty int, price Money) error {
    if o.status != OrderStatusDraft {
        return ErrOrderNotEditable
    }
    o.items = append(o.items, OrderItem{productID, qty, price})
    o.raise(ItemAdded{OrderID: o.id, ProductID: productID})
    return nil
}
```

### Domain Event

```go
// Raised inside aggregate; published after successful persistence
type OrderPlaced struct {
    OrderID    string
    CustomerID string
    TotalPrice Money
    OccurredAt time.Time
}
```

### Repository

```go
// One repository per aggregate root; full object graph in/out
type OrderRepository interface {
    FindByID(ctx context.Context, id OrderID) (*Order, error)
    Save(ctx context.Context, order *Order) error
}
```

### Domain Service

For logic that doesn't naturally belong to a single entity:

```go
// Domain service — stateless, operates on multiple aggregates
type PricingService struct{}

func (s *PricingService) CalculateDiscount(customer *Customer, order *Order) Money {
    if customer.IsVIP() && order.Total().GreaterThan(MinVIPThreshold) {
        return order.Total().Multiply(0.15)
    }
    return Money{}
}
```

## Strategic Patterns

- **Bounded Context**: explicit boundary where a domain model applies; different contexts can use the same word differently (`User` in auth context ≠ `User` in billing context)
- **Context Mapping**: `Shared Kernel`, `Customer/Supplier`, `Anti-Corruption Layer` (ACL) for translating between contexts
- **Ubiquitous Language**: use domain expert terms in code; if code doesn't match the language stakeholders use, the model is wrong

## Anti-Patterns to Avoid

- Anemic domain model — entities with only getters/setters, all logic in services
- Fat service layer — use cases that manipulate raw DB records instead of domain objects
- Leaking domain logic into HTTP handlers
