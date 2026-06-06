---
name: kotlin
description: Kotlin patterns and idioms for JVM microservices. Use when writing Kotlin services, reviewing Kotlin code, or working with Spring Boot / Ktor.
category: lang
tags: [kotlin, jvm, coroutines, spring]
version: 1.0.0
---

# Kotlin Skill

## Language Idioms

- Prefer `data class` for DTOs and value objects; use `copy()` for mutation
- `sealed class` for domain result types: `sealed class Result<out T>`
- Extension functions for domain enrichment: `fun User.isVerified(): Boolean`
- Avoid `!!`; use `?: throw DomainException(...)` or `requireNotNull()`

## Coroutines

- `suspend fun` for all I/O; never block on `Dispatchers.Main`
- Use `Dispatchers.IO` for JDBC; `Dispatchers.Default` for CPU-bound work
- `coroutineScope { launch { } }` for structured concurrency
- `flow {}` for streaming data; collect at the edge (controller/use case)

## Error Handling

```kotlin
sealed class DomainResult<out T> {
    data class Success<T>(val value: T) : DomainResult<T>()
    data class Failure(val error: DomainError) : DomainResult<Nothing>()
}

suspend fun execute(cmd: CreateUserCmd): DomainResult<User> = runCatching {
    val user = User.create(cmd)
    repo.save(user)
    user
}.fold(
    onSuccess = { DomainResult.Success(it) },
    onFailure = { DomainResult.Failure(it.toDomainError()) }
)
```

## Testing

- JUnit 5 + `kotlin.test` assertions
- MockK: `every { repo.findById(any()) } returns mockUser`
- `kotlinx-coroutines-test` + `runTest { }` for coroutine unit tests

## Spring Boot Specifics

- Prefer constructor injection over `@Autowired`
- Use `@ConfigurationProperties(prefix = "app")` + data class for typed config
- `@Transactional` only on use case / service layer, never on repository implementations
