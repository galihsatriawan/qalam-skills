---
name: nodejs
description: Node.js/TypeScript patterns for backend services. Use when writing TypeScript APIs, reviewing Node.js code, or designing Express/NestJS services.
category: lang
tags: [nodejs, typescript, express, nestjs]
version: 1.0.0
---

# Node.js / TypeScript Skill

## Project Layout

```
src/
  domain/          — interfaces, entities, value objects (no runtime deps)
  application/     — use cases, DTOs
  infrastructure/  — DB, cache, messaging implementations
  presentation/    — HTTP controllers, middleware, routes
  shared/          — logger, config, errors
  main.ts          — bootstrap
```

## TypeScript Conventions

- `strict: true` in tsconfig; no `any` except at external boundaries
- Prefer `interface` for object shapes; `type` for unions and aliases
- Use `readonly` on all domain entity fields
- Never use `namespace`; use ES modules

## Error Handling

```typescript
export class DomainError extends Error {
  constructor(message: string, public readonly code: string) {
    super(message);
    this.name = this.constructor.name;
  }
}
export class NotFoundError extends DomainError {
  constructor(resource: string, id: string) {
    super(`${resource} ${id} not found`, "NOT_FOUND");
  }
}
```

## Dependency Injection

```typescript
@injectable()
export class CreateUserUseCase {
  constructor(
    @inject(UserRepository) private readonly repo: IUserRepository,
    @inject(EventBus) private readonly events: IEventBus,
  ) {}

  async execute(cmd: CreateUserCommand): Promise<User> {
    const user = User.create(cmd);
    await this.repo.save(user);
    await this.events.publish(new UserCreatedEvent(user.id));
    return user;
  }
}
```

## Testing

- Jest + ts-jest; prefer hand-rolled fakes for repositories over mocks
- Supertest for HTTP integration tests

## Logging

- `pino` for structured, high-performance logging
- Log level via `LOG_LEVEL` env; default `info` in prod, `debug` in dev

## Configuration

```typescript
import { z } from "zod";
const schema = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
});
export const config = schema.parse(process.env);
```

## Tooling

- `pnpm` preferred for monorepos
- `eslint` + `prettier` enforced in CI; `husky` + `lint-staged` for pre-commit
