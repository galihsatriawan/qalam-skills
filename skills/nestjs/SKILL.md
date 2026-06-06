---
name: nestjs
description: NestJS framework conventions for TypeScript services. Use when building NestJS APIs, writing modules/providers, or structuring Node.js microservices.
category: framework
tags: [nestjs, typescript, nodejs, di]
version: 1.0.0
---

# NestJS Skill

## Module Structure

```
src/
  users/
    users.module.ts
    users.controller.ts
    users.service.ts          — use case orchestrator
    dto/
      create-user.dto.ts
      user-response.dto.ts
    domain/
      user.entity.ts
      user.repository.ts      — interface
    infrastructure/
      typeorm-user.repository.ts
```

## Module Definition

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([UserEntity])],
  controllers: [UsersController],
  providers: [
    UsersService,
    { provide: UserRepository, useClass: TypeOrmUserRepository },
  ],
  exports: [UsersService],
})
export class UsersModule {}
```

## Controller

```typescript
@Controller('v1/users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  @HttpCode(HttpStatus.CREATED)
  async create(@Body() dto: CreateUserDto): Promise<UserResponseDto> {
    const user = await this.usersService.create(dto);
    return UserResponseDto.fromDomain(user);
  }

  @Get(':id')
  async findOne(@Param('id', ParseUUIDPipe) id: string): Promise<UserResponseDto> {
    const user = await this.usersService.findById(id);
    return UserResponseDto.fromDomain(user);
  }
}
```

## DTOs with Class-Validator

```typescript
export class CreateUserDto {
  @IsString()
  @MinLength(1)
  @MaxLength(100)
  name: string;

  @IsEmail()
  email: string;
}
```

## Exception Handling

```typescript
@Catch(DomainError)
export class DomainExceptionFilter implements ExceptionFilter {
  catch(exception: DomainError, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const statusMap = { NOT_FOUND: 404, VALIDATION: 400, CONFLICT: 409 };
    ctx.getResponse().status(statusMap[exception.code] ?? 500).json({
      error: exception.message,
      code: exception.code,
    });
  }
}
```

## Best Practices

- Use `@Injectable()` providers — not singletons via `static instance`
- Guards for auth (`@UseGuards`); interceptors for logging/transform; pipes for validation
- Never inject `Request` directly into services; pass data via DTOs
- Use `ConfigService` (not `process.env`) for type-safe config access
