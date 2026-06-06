---
name: fiber
description: Fiber (Go) HTTP framework conventions. Use when building high-performance REST APIs with Fiber or reviewing Fiber-based Go services.
category: framework
tags: [fiber, go, http, fasthttp]
version: 1.0.0
---

# Fiber Skill

## App Setup

```go
func NewApp(h *Handler) *fiber.App {
    app := fiber.New(fiber.Config{
        ErrorHandler: customErrorHandler,
    })
    app.Use(recover.New(), requestid.New(), logger.New())

    v1 := app.Group("/v1")
    v1.Post("/users", h.CreateUser)
    v1.Get("/users/:id", h.GetUser)
    return app
}
```

## Handler Pattern

```go
func (h *Handler) CreateUser(c *fiber.Ctx) error {
    var req CreateUserRequest
    if err := c.BodyParser(&req); err != nil {
        return fiber.ErrBadRequest
    }
    if err := req.Validate(); err != nil {
        return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{"error": err.Error()})
    }
    user, err := h.useCase.Execute(c.UserContext(), req.ToCommand())
    if err != nil {
        return err // handled by ErrorHandler
    }
    return c.Status(fiber.StatusCreated).JSON(toResponse(user))
}
```

## Custom Error Handler

```go
func customErrorHandler(c *fiber.Ctx, err error) error {
    code := fiber.StatusInternalServerError
    var e *fiber.Error
    if errors.As(err, &e) {
        code = e.Code
    }
    return c.Status(code).JSON(fiber.Map{"error": err.Error()})
}
```

## Key Differences from Gin

- `c.UserContext()` for the Go `context.Context` (not `c.Request.Context()`)
- Return errors from handlers; use a central `ErrorHandler` — don't call `c.JSON()` for errors and return nil
- Fiber uses `fasthttp` under the hood — `*fiber.Ctx` is NOT compatible with `net/http`; don't pass it to middleware that expects `http.Handler`
- `app.Listen(":3000")` blocks; use `app.ListenTLS` for TLS
