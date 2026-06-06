---
name: payment
description: Payment service domain patterns, idempotency, and financial data handling. Use when building payment flows, handling transactions, or designing billing services.
category: domain
tags: [payment, billing, idempotency, financial, pci]
version: 1.0.0
---

# Payment Domain Skill

## Core Invariants

- **Never lose money** — every charge, refund, and transfer must be durable before acknowledging success
- **Idempotency is mandatory** — payment operations must be safe to retry
- **Audit trail is immutable** — never update or delete transaction records; append-only
- **Use integers for money** — store and compute in the smallest currency unit (cents, pence); never use `float`

## Money Type

```go
type Money struct {
    Amount   int64    // in smallest currency unit (e.g., cents)
    Currency string   // ISO 4217: "USD", "IDR", "SGD"
}

func (m Money) Add(other Money) (Money, error) {
    if m.Currency != other.Currency {
        return Money{}, fmt.Errorf("currency mismatch: %s vs %s", m.Currency, other.Currency)
    }
    return Money{Amount: m.Amount + other.Amount, Currency: m.Currency}, nil
}
```

## Idempotency Pattern

```go
// Every state-changing payment operation requires an idempotency key
type ChargeRequest struct {
    IdempotencyKey string    // client-provided UUID; cache response for 24h
    CustomerID     string
    Amount         Money
    PaymentMethod  string
    Description    string
}

// Implementation: check-then-insert with DB unique constraint on idempotency_key
func (s *PaymentService) Charge(ctx context.Context, req ChargeRequest) (*Transaction, error) {
    // 1. Check existing
    if tx, err := s.repo.FindByIdempotencyKey(ctx, req.IdempotencyKey); err == nil {
        return tx, nil  // replay cached response
    }
    // 2. Execute
    tx, err := s.gateway.Charge(ctx, req)
    if err != nil {
        return nil, err
    }
    // 3. Persist with idempotency key (unique constraint prevents duplicates)
    return s.repo.SaveWithKey(ctx, tx, req.IdempotencyKey)
}
```

## Transaction States

```
PENDING → AUTHORIZED → CAPTURED → SETTLED
         ↓             ↓
       FAILED        REFUNDED
                       ↓
                   PARTIALLY_REFUNDED
```

Never skip states. State transitions are the source of truth.

## Payment Gateway Integration

- Always use the gateway's idempotency key support when available
- Implement webhook handlers idempotently — gateway may send duplicate events
- Reconcile via webhook AND polling — never rely on webhooks alone
- Store raw gateway response for debugging; map to internal state separately

## Security / PCI

- Never log full card numbers, CVV, or raw payment tokens — log only last 4 digits
- Store only gateway tokens (never raw card data) — offload PCI scope to gateway
- All payment API endpoints require authentication; rate-limit aggressively
- Audit log every access to payment records (who, when, what)

## Refund Handling

```go
type RefundRequest struct {
    OriginalTransactionID string
    Amount                Money     // partial refund if less than original
    Reason                string
    IdempotencyKey        string
}
```

- Validate refund amount ≤ original charge minus already-refunded amount
- Refunds are separate transactions — link to original but never modify it
