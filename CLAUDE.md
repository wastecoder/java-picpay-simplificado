# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Contexto do projeto

Este repositório é uma tradução de Kotlin → Java de um desafio de programação de um amigo do usuário. O objetivo de aprendizado é arquitetura hexagonal, race conditions, JaCoCo etc. A tradução **não é literal**: precisa ser semanticamente idiomática em Java. Exemplos de diferenças já conhecidas:

- Onde o original usa `Pair` (Kotlin), aqui usa-se `record`.
- `record` nunca deve ser declarado dentro de uma interface — cada record vai em seu próprio arquivo (orientação explícita do autor do desafio).

Quando o usuário compartilhar arquivos `.kt` do projeto original, trate-os como referência de comportamento, não como modelo de estrutura — adapte para as convenções Java descritas abaixo.

## Stack

Java 21, Spring Boot 3.2.6, Spring Cloud 2023.0.0 (OpenFeign + Resilience4j circuit breaker), Spring Data JPA, Flyway, Spring Security + `com.auth0:java-jwt`, Lombok, springdoc-openapi. Gradle Kotlin DSL. PostgreSQL 16 (Docker); H2 on runtime classpath. `@EnableFeignClients` is on `PicpaySimplificadoApplication`.

## Common commands

Run via the Gradle wrapper (`./gradlew` on bash, `gradlew.bat` on cmd).

- Build: `./gradlew build`
- Run app: `./gradlew bootRun`  (default profile is `docker` — see `application.yaml`)
- All tests: `./gradlew test`
- Single test class: `./gradlew test --tests "com.wastecoder.picpay.PicpaySimplificadoApplicationTests"`
- Single test method: `./gradlew test --tests "com.wastecoder.picpay.PicpaySimplificadoApplicationTests.contextLoads"`
- Start Postgres: `docker compose up -d` (exposes `localhost:5433`, db `picpay`, user/pass `postgres`)
- OpenAPI UI when running: `http://localhost:8080/swagger-ui.html`

## Architecture — hexagonal by feature module

Top-level packages under `com.wastecoder.picpay`: **`user`**, **`transaction`**, **`common`**. Each feature module follows the same three-layer split; dependency direction only ever points **inward** (adapters → domain, never the reverse).

```
<module>/
  domain/                    ← pure Java, no Spring/JPA imports
    model/                   aggregates (User, Transaction, TokenSession) — self-validating, final fields, Lombok @Getter @Builder(toBuilder=true)
    enums/
    exceptions/              extend common.domain.exceptions.ApplicationException
    viewmodels/              Java records used as Commands / Results / enums crossing the port boundary
    ports/input/             use-case interfaces: *UseCase
    ports/output/            driven ports: *Repository, *Gateway
  usecases/                  use-case implementations: *UseCaseImpl, annotated @Service
  adapter/                   framework wiring — everything Spring knows about
    controller/              @RestController + request/response records with @JsonProperty (snake_case)
    client/                  @FeignClient interface (*Client) + Gateway impl (*GatewayImpl) wrapping it
    repository/              Gateway impl (*RepositoryImpl) + Spring Data interface (*Database) + entity/ + mapper/
    crypto/, token/, ...     other adapter impls
```

**Naming is load-bearing** — the suffix tells you the role:

| Suffix | Role | Location |
|---|---|---|
| `*UseCase` | Input port (interface) | `domain/ports/input/` |
| `*UseCaseImpl` | Input port impl, `@Service` | `usecases/` |
| `*Repository`, `*Gateway` | Output port (interface) | `domain/ports/output/` |
| `*RepositoryImpl`, `*GatewayImpl` | Output port impl | `adapter/repository/` or `adapter/<concern>/` |
| `*Client` | `@FeignClient` interface (raw HTTP contract) | `adapter/client/` |
| `*Database` | Spring Data `JpaRepository` | `adapter/repository/database/` |
| `*Entity` | JPA entity | `adapter/repository/entity/` |
| `*Command`, `*Result` | DTO records crossing the port boundary | `domain/viewmodels/` |
| `*Request`, `*Response` | HTTP DTOs with `toCommand()` / `toModel()` helpers | `adapter/controller/request\|response/` |

## Domain model conventions

- Hand-written aggregates (`User`, `Transaction`): final fields, Lombok `@Getter @Builder(toBuilder=true)`, a single private `validate()` called from the constructor that throws `ApplicationException(HttpStatus.BAD_REQUEST, ...)`.
- Domain model carries the business id as a `UUID`; JPA entity extends `common.adapter.repository.AbstractJpaPersistable<Long>` which provides the DB `id` (bigserial), `createdAt`, `updatedAt`. A separate `external_id UUID` column is the bridge. **Mappers** in `adapter/repository/mapper/` convert between model and entity — keep DB `id` internal.
- Exceptions inherit `ApplicationException extends ResponseStatusException`, so throwing one in a use case produces the right HTTP status automatically — no `@ControllerAdvice` exists.

## External HTTP + resilience

Every outbound HTTP dependency follows the same three-part shape:

1. A `*Client` Feign interface annotated `@FeignClient("<name>")` in `adapter/client/`.
2. A `*GatewayImpl` (`@Component`) implementing the domain output port, holding the `*Client`, with `@CircuitBreaker(name = "<name>", fallbackMethod = "...")` on the call method and a matching `*Fallback(... , Throwable ex)` method that logs and returns a safe default.
3. Config keyed by the **same `<name>`** in `application.yaml`:
   - URL + timeouts under `spring.cloud.openfeign.client.config.<name>`
   - Circuit breaker tuning under `resilience4j.circuitbreaker.instances.<name>`

Current instances: `notify-user`, `transfer-validation`. When adding a new client, add entries in all three places with the same name or Feign will fail to bind.

## Persistence

- Flyway migrations at `src/main/resources/db/migration/V*__*.sql`. `spring.jpa.hibernate.ddl-auto=validate` — schema changes go through a new `V{n}__` file, never via JPA auto-DDL.
- PostgreSQL-specific: `V1` creates a `user_type` enum; `UserEntity.type` maps to it via `@JdbcTypeCode(SqlTypes.NAMED_ENUM)`. Tests that spin up H2 will need equivalent setup or a profile switch.
- `User` balance has a DB-level `CHECK (balance >= 0)` constraint; `UserEntityDatabase` exposes `updateBalanceWithPlusOperation` / `updateBalanceWithMinusOperation` as `@Modifying` JPQL updates (atomic column math, not read-modify-write).

## Config & profiles

- `application.yaml` is the base; `application-docker.yml` is the active profile (`spring.profiles.active: docker`) and holds Feign/circuit-breaker config.
- Env vars (all have literal defaults in `application.yaml` suitable for local dev — do not rely on these in prod):
  - `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`
  - `JWT_GENERATOR_SIGNATURE_SECRET`, `APP_JWT_ISSUER`
  - `CLIENT_TRANSFER_VALIDATOR`, `CLIENT_NOTIFY_SENDER`

## Auth

- `JwtTokenConfiguration` (in `common/adapter/controller/security/`) publishes `Algorithm` (HMAC512) and `JWTVerifier` beans. `TokenGatewayImpl` signs tokens with `sub=user.externalId`, `iss=${security.jwt.issuer}`, TTL `${security.jwt.expires-after}` seconds.
- No `SecurityFilterChain` is wired yet — Spring Security is on the classpath but endpoints are currently open.

## Current state (2026-05-08, on `main`)

Both feature modules are end-to-end:

- **`user`** — five HTTP endpoints: `POST /api/v1/users` (create), `GET /api/v1/users` (paginated list, public fields only), `GET /api/v1/users/{user_id}` (full payload minus password), `POST /api/v1/users/{user_id}/deposit` (atomic credit), and `POST /api/v1/auth/login` (JWT). Use cases: `CreateUserUseCaseImpl`, `LoginUserUseCaseImpl`, `DepositUseCaseImpl`, `ListUsersUseCaseImpl`, `GetUserByIdUseCaseImpl`. **Note:** `DepositUseCaseImpl` does not restrict by `UserType` today — both `COMMON` and `MERCHANT` may deposit.
- **`transaction`** — complete: `TransferUseCaseImpl`, `TransactionRepositoryImpl`, `TransactionController`, both Feign clients with circuit breakers, integration test covering happy path, validator-denies, and a 10-thread concurrency scenario.
- **Shared paginação** lives in `common/domain/viewmodels/` (`PageQuery`, `PagedResult`, `SortOrder`, `SortDirection`) and `common/adapter/controller/response/PageResponse<T>` — reuse those when adding the next paginated endpoint.
