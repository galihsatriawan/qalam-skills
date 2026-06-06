---
name: ecommerce
description: E-commerce domain patterns for catalog, cart, order, and inventory services. Use when building marketplace or e-commerce microservices.
category: domain
tags: [ecommerce, order, catalog, inventory, cart]
version: 1.0.0
---

# E-commerce Domain Skill

## Core Bounded Contexts

```
Catalog       — products, variants, pricing, search
Cart          — shopping session, line items, promotions
Order         — placed orders, fulfillment lifecycle
Inventory     — stock levels, reservations, warehousing
Payment       — charges, refunds (see payment skill)
Shipping      — carriers, tracking, delivery estimates
```

## Product / Catalog

```go
type Product struct {
    ID          string
    SKU         string          // unique, human-readable
    Name        string
    Description string
    Variants    []Variant       // size, color, etc.
    Status      ProductStatus   // DRAFT, ACTIVE, ARCHIVED
}

type Variant struct {
    ID        string
    Attributes map[string]string  // {"size": "L", "color": "red"}
    Price     Money
    StockSKU  string              // links to Inventory context
}
```

## Cart (Session-based)

- Cart is ephemeral — store in Redis with TTL; persist to DB only on checkout
- Validate stock and price at checkout, not at add-to-cart (prices change)
- Cart belongs to a session, not necessarily a logged-in user; merge on login

```go
type CartItem struct {
    VariantID string
    Quantity  int
    // DO NOT store price here — always fetch current price at checkout
}
```

## Order Lifecycle

```
CREATED → PAYMENT_PENDING → PAID → FULFILLING → SHIPPED → DELIVERED
                ↓               ↓         ↓
            CANCELLED       REFUNDED   RETURN_REQUESTED → RETURNED
```

- Orders are append-only after creation; use status transitions, never update in place
- Each state transition emits a domain event consumed by other services (inventory, notification)

## Inventory Reservation Pattern

```go
// Two-phase stock management:
// 1. Reserve at order placement (soft lock)
// 2. Deduct at fulfillment confirmation
// 3. Release reservation on cancellation or timeout

type StockReservation struct {
    OrderID   string
    VariantID string
    Quantity  int
    ExpiresAt time.Time  // release after N hours if order not confirmed
}
```

## Pricing Rules

- Store base price on variant; compute promotions/discounts at checkout
- Never modify historical order prices — snapshot price at order creation
- Price display: show inclusive tax in B2C, exclusive in B2B

## Search / Catalog Query

- Keep search index (Elasticsearch/Typesense) updated via events, not direct DB reads
- Always degrade gracefully if search is unavailable — fall back to DB query
- Product availability in search results may lag by seconds; confirm stock at cart/checkout
