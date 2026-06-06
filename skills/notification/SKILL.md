---
name: notification
description: Notification service patterns for multi-channel delivery. Use when building notification services, designing delivery pipelines, or handling email/SMS/push.
category: domain
tags: [notification, email, sms, push, webhook]
version: 1.0.0
---

# Notification Domain Skill

## Core Design Principles

- **Decouple from business flow** — notifications are side effects; never block the main transaction
- **At-least-once delivery** — assume failures; design consumers to be idempotent
- **Channel agnostic core** — the domain doesn't know if it's email or SMS; that's infrastructure

## Notification Model

```go
type Notification struct {
    ID          string
    RecipientID string
    Type        NotificationType    // ORDER_SHIPPED, PAYMENT_FAILED, etc.
    Channel     Channel             // EMAIL, SMS, PUSH, WEBHOOK
    Status      DeliveryStatus      // PENDING → SENT → DELIVERED | FAILED
    Payload     map[string]string   // template variables
    ScheduledAt time.Time
    SentAt      *time.Time
    Attempts    int
    MaxAttempts int
}

type DeliveryStatus string
const (
    StatusPending   DeliveryStatus = "pending"
    StatusSent      DeliveryStatus = "sent"
    StatusDelivered DeliveryStatus = "delivered"
    StatusFailed    DeliveryStatus = "failed"
)
```

## Delivery Pipeline

```
Business Event → [Event Bus] → Notification Service
                                ↓
                        Template Engine (render)
                                ↓
                        Channel Router
                        ↓       ↓       ↓
                     Email    SMS     Push
                     (SES)  (Twilio) (FCM/APNs)
                                ↓
                        Delivery Status Store
                                ↓
                        Retry Queue (exponential backoff)
```

## Idempotency

```go
// Use business event ID as idempotency key
// Prevent duplicate notifications for the same event
func (s *Service) Handle(ctx context.Context, event OrderShippedEvent) error {
    key := fmt.Sprintf("order_shipped:%s", event.OrderID)
    sent, _ := s.store.WasSent(ctx, key)
    if sent {
        return nil  // already delivered
    }
    if err := s.deliver(ctx, event); err != nil {
        return err
    }
    return s.store.MarkSent(ctx, key, 24*time.Hour)
}
```

## Retry Strategy

```go
func backoff(attempt int) time.Duration {
    // 1min, 5min, 15min, 1h, 4h
    delays := []time.Duration{1, 5, 15, 60, 240}
    if attempt >= len(delays) {
        return 240 * time.Minute
    }
    return time.Duration(delays[attempt]) * time.Minute
}
```

- Retry transient failures (network timeout, provider rate limit)
- Dead-letter queue for permanent failures; alert on high DLQ rate
- Max attempts: 5 for email, 3 for SMS (cost), 7 for push

## Template Management

- Store templates in DB or files; version them
- Support multiple locales per template
- Sanitize all user-provided variables before rendering (prevent injection)

## User Preferences

- Always respect `unsubscribe` / `opt-out` before sending marketing notifications
- Honor channel preferences: some users want only push, not SMS
- Log all sends for compliance; retain for regulatory period (often 7 years for transactional)
