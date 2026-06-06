---
name: grpc
description: gRPC service design, protobuf conventions, and inter-service patterns. Use when designing or implementing gRPC services, writing proto files, or setting up service-to-service communication.
category: framework
tags: [grpc, protobuf, rpc, microservice]
version: 1.0.0
---

# gRPC Skill

## Proto File Conventions

```proto
syntax = "proto3";
package user.v1;
option go_package = "gen/user/v1";

service UserService {
  rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (stream User);
}

message CreateUserRequest {
  string name = 1;
  string email = 2;
}
```

- Use `google/protobuf/timestamp.proto` for timestamps — never string
- Use `google/protobuf/wrappers.proto` for optional scalars

## Versioning

- Always namespace with version: `package user.v1`
- Breaking changes → new package version (`user.v2`); run old + new simultaneously
- Non-breaking additions (new fields, new RPCs) are safe in same version

## Error Handling

- Use standard gRPC status codes: `NOT_FOUND`, `INVALID_ARGUMENT`, `ALREADY_EXISTS`, `PERMISSION_DENIED`
- Include `google.rpc.ErrorInfo` for machine-readable detail
- Never return HTTP 200 with error embedded in the body

```go
return nil, status.Errorf(codes.NotFound, "user %s not found", id)
```

## Interceptors (Middleware)

- Authentication: validate JWT/mTLS in a server interceptor; attach to context
- Logging: structured log entry/exit with method, duration, status code
- Tracing: propagate OpenTelemetry trace context via metadata

## Deadlines & Retries

- Always set a deadline: `ctx, cancel := context.WithTimeout(ctx, 5*time.Second)`
- Idempotent RPCs are safe to retry; state-changing RPCs need idempotency keys
- Exponential backoff for `UNAVAILABLE`, `RESOURCE_EXHAUSTED`

## Testing

- Use `bufconn` in-process listener for unit tests; no real port needed
- Detect breaking changes in CI: `buf breaking --against HEAD`

## Buf CLI

```bash
buf lint
buf generate
buf breaking --against HEAD
```
