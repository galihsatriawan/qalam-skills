---
name: auth
description: Authentication and authorization patterns. Use when building auth services, implementing JWT/session flows, or designing RBAC/ABAC access control.
category: domain
tags: [auth, jwt, oauth2, rbac, security]
version: 1.0.0
---

# Auth Domain Skill

## Authentication vs Authorization

- **Authentication** (AuthN): who are you? → verify identity → issue token
- **Authorization** (AuthZ): what can you do? → check permissions → allow/deny

## JWT Conventions

```go
// Claims — keep minimal; sensitive data does not belong in JWT
type Claims struct {
    jwt.RegisteredClaims
    UserID string   `json:"uid"`
    Roles  []string `json:"roles"`
    // Never include: passwords, PII beyond ID, internal DB IDs
}

// Always validate: expiry, issuer, audience, signature algorithm
func ValidateToken(tokenStr, secret string) (*Claims, error) {
    token, err := jwt.ParseWithClaims(tokenStr, &Claims{},
        func(t *jwt.Token) (any, error) {
            if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("unexpected signing method: %v", t.Header["alg"])
            }
            return []byte(secret), nil
        },
    )
    if err != nil || !token.Valid {
        return nil, ErrInvalidToken
    }
    return token.Claims.(*Claims), nil
}
```

## Token Storage (Frontend)

- `httpOnly` + `Secure` + `SameSite=Strict` cookie for session tokens
- Never store tokens in `localStorage` (XSS vulnerable)
- Refresh token in cookie; access token short-lived (15min) in memory

## Password Handling

```go
import "golang.org/x/crypto/bcrypt"

// Always bcrypt with cost ≥ 12; never MD5/SHA-1/SHA-256 for passwords
func HashPassword(plain string) (string, error) {
    hash, err := bcrypt.GenerateFromPassword([]byte(plain), 12)
    return string(hash), err
}

func CheckPassword(plain, hash string) bool {
    return bcrypt.CompareHashAndPassword([]byte(hash), []byte(plain)) == nil
}
```

## RBAC Pattern

```go
type Permission string
const (
    PermReadOrder   Permission = "order:read"
    PermCreateOrder Permission = "order:create"
    PermRefundOrder Permission = "order:refund"
)

type Role struct {
    Name        string
    Permissions []Permission
}

// Check at use-case boundary, not inside domain
func (uc *CreateOrderUseCase) Execute(ctx context.Context, cmd CreateOrderCmd) (*Order, error) {
    actor := auth.ActorFromContext(ctx)
    if !actor.Can(PermCreateOrder) {
        return nil, ErrForbidden
    }
    // ...
}
```

## OAuth2 / OIDC (Third-Party Login)

- Use a library (`golang.org/x/oauth2`, `ory/fosite`, Keycloak) — never implement OAuth2 yourself
- Validate `state` parameter to prevent CSRF; verify `nonce` for OIDC
- Exchange code for token server-side; never expose `client_secret` to frontend

## Rate Limiting Auth Endpoints

- Login: 5 attempts per IP per minute, then exponential backoff
- Password reset: 3 requests per email per hour
- Return `401` for all failures (don't distinguish "user not found" vs "wrong password")

## Session Invalidation

- Maintain a token revocation list (Redis) for immediate logout
- Rotate refresh tokens on every use (refresh token rotation)
- Invalidate all sessions on password change
