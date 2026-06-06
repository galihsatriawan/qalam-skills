---
name: gin
description: Gin HTTP framework conventions for Go services. Use when building REST APIs with Gin, writing middleware, or structuring Go HTTP handlers.
category: framework
tags: [gin, go, http, middleware]
version: 1.0.0
---

# Gin Skill

## Router Structure

```go
func NewRouter(h *Handler) *gin.Engine {
    r := gin.New()
    r.Use(gin.Recovery(), requestIDMiddleware(), loggerMiddleware())

    v1 := r.Group("/v1")
    {
        users := v1.Group("/users")
        users.POST("", h.CreateUser)
        users.GET("/:id", h.GetUser)
        users.PATCH("/:id", h.UpdateUser)
    }
    return r
}
```

## Handler Pattern

```go
func (h *Handler) CreateUser(c *gin.Context) {
    var req CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    user, err := h.useCase.Execute(c.Request.Context(), req.ToCommand())
    if err != nil {
        handleError(c, err)
        return
    }
    c.JSON(http.StatusCreated, toResponse(user))
}
```

## Middleware

```go
func requestIDMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        id := c.GetHeader("X-Request-ID")
        if id == "" {
            id = uuid.NewString()
        }
        c.Set("request_id", id)
        c.Header("X-Request-ID", id)
        c.Next()
    }
}
```

## Error Mapping

```go
func handleError(c *gin.Context, err error) {
    var domainErr *DomainError
    switch {
    case errors.As(err, &domainErr) && domainErr.Code == "NOT_FOUND":
        c.JSON(http.StatusNotFound, errorResponse(err))
    case errors.As(err, &domainErr) && domainErr.Code == "VALIDATION":
        c.JSON(http.StatusBadRequest, errorResponse(err))
    default:
        c.JSON(http.StatusInternalServerError, gin.H{"error": "internal error"})
    }
}
```

## Best Practices

- Use `gin.New()` not `gin.Default()` in production (control your middleware stack)
- Bind with `ShouldBind*` (returns error) not `Bind*` (writes 400 and returns)
- Avoid storing large objects in `gin.Context`; pass through `context.Context`
- Use `c.Request.Context()` when calling use cases — respects client cancellation
