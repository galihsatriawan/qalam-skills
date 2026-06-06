---
name: java
description: Java 17+ patterns and conventions for enterprise microservices. Use when writing Java services, reviewing Java code, or working with Spring Boot.
category: lang
tags: [java, spring-boot, maven, gradle]
version: 1.0.0
---

# Java Skill

## Modern Java (17+)

- Records for DTOs: `record CreateUserRequest(String name, String email) {}`
- Sealed classes: `sealed interface Result<T> permits Success, Failure`
- Pattern matching: `if (result instanceof Success<User> s) { return s.value(); }`
- `Optional` only in return types, never as a field or parameter type

## Error Handling

```java
public class DomainException extends RuntimeException {
    private final String code;
    public DomainException(String code, String message) {
        super(message);
        this.code = code;
    }
}

@ExceptionHandler(DomainException.class)
ResponseEntity<ErrorResponse> handle(DomainException ex) {
    return ResponseEntity.badRequest().body(new ErrorResponse(ex.getCode(), ex.getMessage()));
}
```

## Dependency Injection (Spring)

- Constructor injection only; never `@Autowired` on fields
- `@Component` on infrastructure; `@Service` on use cases; `@Repository` on data access

## Testing

```java
@Test
void createUser_savesAndReturnsUser() {
    var repo = mock(UserRepository.class);
    var uc = new CreateUserUseCase(repo);
    var cmd = new CreateUserCommand("Alice", "alice@example.com");

    var result = uc.execute(cmd);

    assertThat(result.name()).isEqualTo("Alice");
    verify(repo).save(any(User.class));
}
```

## Spring Boot Best Practices

- `@ConfigurationProperties` + record for typed configuration
- `application.yml` over `application.properties`
- `spring.jpa.open-in-view=false` to avoid lazy-load issues
- `@Transactional` on use case / service layer only
