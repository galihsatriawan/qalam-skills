---
name: spring-boot
description: Spring Boot conventions for Java/Kotlin microservices. Use when building Spring Boot services, configuring Spring beans, or reviewing Spring-based code.
category: framework
tags: [spring-boot, java, kotlin, jvm]
version: 1.0.0
---

# Spring Boot Skill

## Project Structure

```
src/main/java/<package>/
  domain/          — entities, value objects, repository interfaces
  application/     — use cases, command/query handlers
  infrastructure/  — JPA repos, messaging, HTTP clients
  presentation/    — REST controllers, request/response DTOs
  config/          — @Configuration classes
```

## Configuration

```java
@ConfigurationProperties(prefix = "app")
public record AppConfig(
    String serviceUrl,
    Duration timeout,
    int maxRetries
) {}

// application.yml
app:
  service-url: http://payment-service
  timeout: PT5S
  max-retries: 3
```

## Repository + Transaction

```java
// Interface in domain
public interface UserRepository {
    Optional<User> findById(UUID id);
    User save(User user);
}

// @Transactional only on service/use-case layer
@Service
@Transactional
public class UserService {
    private final UserRepository repo;
    // ...
}
```

## Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(DomainException.class)
    ProblemDetail handle(DomainException ex) {
        var detail = ProblemDetail.forStatus(ex.status());
        detail.setTitle(ex.getMessage());
        detail.setProperty("code", ex.code());
        return detail;
    }
}
```

## Key Settings

```yaml
spring:
  jpa:
    open-in-view: false          # critical — prevent lazy-load issues
    show-sql: false
  datasource:
    hikari:
      maximum-pool-size: 10
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

## Testing

- `@SpringBootTest` only for integration tests
- `@DataJpaTest` for repository slice tests
- `@WebMvcTest` for controller slice tests (fast, no full context)
- Use `Testcontainers` for real DB in integration tests
