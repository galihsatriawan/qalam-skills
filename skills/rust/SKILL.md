---
name: rust
description: Rust patterns, ownership idioms, and async conventions. Use when writing Rust services, reviewing Rust code, or working with tokio async runtime.
category: lang
tags: [rust, async, tokio, ownership]
version: 1.0.0
---

# Rust Skill

## Project Layout

```
src/
  main.rs           — binary entrypoint
  cli.rs            — CLI definitions (clap)
  config.rs         — Config struct, env loading
  domain/           — pure types, no I/O
  commands/         — one file per command/handler
  repository/       — trait definitions + implementations
  error.rs          — unified error type
```

## Error Handling

- Define a unified `Error` enum with `thiserror::Error`; never expose raw `anyhow` at library boundaries
- Use `anyhow::Result` in binaries and command handlers
- Wrap with context: `path.metadata().context("reading metadata")?`
- Avoid `unwrap()` and `expect()` outside tests; use `?` or handle explicitly

```rust
#[derive(thiserror::Error, Debug)]
pub enum DomainError {
    #[error("not found: {0}")]
    NotFound(String),
    #[error("validation failed: {0}")]
    Validation(String),
}
```

## Ownership & Borrowing

- Prefer `&str` over `&String`, `&[T]` over `&Vec<T>` in function signatures
- Return `String` / `Vec<T>` when ownership is transferred
- Use `Cow<'_, str>` when a function sometimes allocates and sometimes doesn't
- Avoid cloning in hot paths; clone at boundaries (API response → internal type)

## Async (tokio)

- `#[tokio::main]` only in `main.rs`; everything else takes `async fn`
- Never block inside async (no `std::thread::sleep`)
- Use `tokio::spawn` for fire-and-forget; collect with `JoinSet` for bounded parallelism
- `tokio::sync::Mutex` for async critical sections; `std::sync::Mutex` for sync-only state
- Prefer `tokio::fs` over `std::fs` inside async contexts

## Traits & Generics

```rust
#[async_trait::async_trait]
pub trait UserRepository: Send + Sync {
    async fn find_by_id(&self, id: Uuid) -> Result<User, DomainError>;
    async fn save(&self, user: &User) -> Result<(), DomainError>;
}
```

## Testing

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn create_user_returns_id() {
        let repo = InMemoryUserRepo::default();
        let uc = CreateUserUseCase::new(repo);
        let result = uc.execute(CreateUserCmd { name: "Alice".into() }).await;
        assert!(result.is_ok());
    }
}
```

## Serialization (serde)

- Derive `Serialize, Deserialize` on all DTO / API types
- Use `#[serde(rename_all = "camelCase")]` for JSON APIs
- `#[serde(default)]` on optional fields with sensible defaults
- `#[serde(skip_serializing_if = "Option::is_none")]` to suppress null fields

## Logging

- Use `tracing` crate with `tracing-subscriber` for structured, async-aware logging
- Instrument async functions: `#[tracing::instrument(skip(db))]`
- Include `request_id` and `service` fields in every span
