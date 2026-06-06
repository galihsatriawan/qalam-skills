# qalam-skills

Extended skill registry for [Qalam](https://github.com/galihsatriawan/qalam) — the spec-driven AI development workflow CLI.

All skills in this registry use the **[skills.sh](https://www.skills.sh) compatible format** (`SKILL.md` with YAML frontmatter), so they work with both the skills.sh ecosystem and Qalam.

## Install a skill

```bash
# From qalam CLI (primary)
qalam skill install @golang
qalam skill install @clean-arch
qalam skill install @payment

# From skills.sh CLI (also works)
npx skills add galihsatriawan/qalam-skills --skill golang --all --yes
```

## Available Skills

### Language (`lang/`)

| Skill | Description |
|-------|-------------|
| `@golang` | Go patterns, idioms, concurrency, testing |
| `@rust` | Rust ownership, async (tokio), error handling |
| `@python` | Python patterns, FastAPI, Pydantic, asyncio |
| `@nodejs` | TypeScript/Node.js patterns, DI, testing |
| `@kotlin` | Kotlin idioms, coroutines, Spring Boot |
| `@java` | Java 17+ patterns, Spring Boot, testing |

### Framework (`framework/`)

| Skill | Description |
|-------|-------------|
| `@grpc` | gRPC + protobuf design, interceptors, Buf CLI |
| `@rest-api` | REST design, HTTP conventions, pagination, idempotency |
| `@gin` | Gin (Go) HTTP framework patterns |
| `@fiber` | Fiber (Go) HTTP framework patterns |
| `@fastapi` | FastAPI patterns, routers, middleware |
| `@nestjs` | NestJS modules, guards, pipes, DI |
| `@spring-boot` | Spring Boot configuration, slicing, Testcontainers |

### Pattern (`pattern/`)

| Skill | Description |
|-------|-------------|
| `@clean-arch` | Clean Architecture layers and dependency rule |
| `@hexagonal` | Hexagonal Architecture (Ports & Adapters) |
| `@cqrs` | Command Query Responsibility Segregation |
| `@event-sourcing` | Event store, aggregates, projections |
| `@ddd` | Domain-Driven Design tactical patterns |

### Domain (`domain/`)

| Skill | Description |
|-------|-------------|
| `@payment` | Payment idempotency, money type, audit trail, PCI |
| `@auth` | JWT, OAuth2, RBAC, password handling, rate limiting |
| `@notification` | Multi-channel delivery, retry, idempotency |
| `@ecommerce` | Catalog, cart, order lifecycle, inventory reservation |

## Skill Format

Each skill is a single `SKILL.md` file with YAML frontmatter:

```markdown
---
name: skill-name
description: Brief description of what this skill provides
category: lang | framework | pattern | domain
tags: [tag1, tag2]
version: 1.0.0
---

# Skill Name

## Patterns & Conventions
...
```

This format is compatible with [skills.sh](https://www.skills.sh) — users of any skills.sh-supported AI tool can install these skills directly.

## Contributing

1. Fork this repo
2. Create `skills/<name>/SKILL.md` with frontmatter + content
3. Open a PR — or use `qalam skill publish <name>` to automate the PR flow

## Related

- [Qalam CLI](https://github.com/galihsatriawan/qalam) — the spec-driven workflow tool
- [skills.sh](https://www.skills.sh) — community skills registry (primary ecosystem)
