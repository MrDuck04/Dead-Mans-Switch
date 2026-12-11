# AegisVault: Zero-Knowledge Dead Man's Switch (Spring Boot Learning Project)

A digital will vault where the owner encrypts secrets **in the browser**, the server stores only ciphertext plus one half of the key, and a scheduled check-in system decides when the second half may be released to a beneficiary.

This is a **learning project**. The goal is to learn core Spring Boot concepts by building something real, so the backend is **Spring Boot**, the frontend is a tiny static page, and every phase adds a few new Spring ideas.

> **Do not store real secrets** in this app until the cryptography and security code have had an independent review.

---

## 1. Decisions

| # | Decision | Choice | Why |
|---|----------|--------|-----|
| 1 | Backend | **Spring Boot**, Java 21, Maven | The whole point of the project is learning Spring Boot. |
| 2 | Spring Boot version | **Latest stable 4.x**, taken from [start.spring.io](https://start.spring.io) | 3.4 is out of free support. Some older tutorials target 3.x and may need small tweaks. |
| 3 | Frontend | Vanilla HTML + ES-module JavaScript in `src/main/resources/static` | No build step and no React. All Web Crypto code stays readable. |
| 4 | Auth (Phase 1) | Email + password, stateless **JWT (HS256)** | Simple and teaches Spring Security properly. Google OAuth2 comes later. |
| 5 | Database | **PostgreSQL** (local Docker), schema managed by **Flyway** | Versioned migrations. Hibernate only validates the schema. |
| 6 | Time | Inject a `java.time.Clock` bean from day one | Makes time-warp testing trivial in Phase 2. |
| 7 | Tests | JUnit 5 + Testcontainers (PostgreSQL) | Tests run against a real database, not a mock. |

---

## 2. Phased Roadmap

| Phase | Focus | New Spring concepts |
|-------|-------|---------------------|
| **1** | Auth, vault CRUD, browser encryption and key split | MVC, JPA, Flyway, Security filter chain, validation, error handling, tests |
| **2** | Check-in endpoints, state machine, scheduler | `@Scheduled`, `@Transactional`, `Clock`, domain events, audit log |
| **3** | Beneficiary claim portal, webhooks, Google OAuth2 | Public endpoints, `RestClient`, SSRF validation, OAuth2 login |

Phase 1 is fully specified in **Section 7** at the end of this document.

---

## 3. Product Concept

- **Owner** writes a secret, picks a check-in interval and a grace period, and the browser encrypts it with AES-256-GCM.
- The 256-bit key is split into two shares. **Share A (server share)** is stored with the ciphertext. **Share B (beneficiary share)** is shown once to the owner and never sent to the server.
- **Phase 2:** if the owner misses a check-in and then the grace window, the vault moves `ARMED -> GRACE_PERIOD -> RELEASED`.
- **Phase 3:** once `RELEASED`, the beneficiary opens a claim link, the server returns ciphertext + Share A, and the browser combines it with Share B to decrypt locally.

**Why a grace period:** a missed weekend or a spam-filtered reminder should not leak secrets. The state machine separates "late" from "released".

---

## 4. Architecture

```
┌──────────────────────────────────────────────────────────┐
│            STATIC CLIENT (HTML + vanilla JS)             │
│  In-memory JWT        Web Crypto: AES-256-GCM + Shamir   │
└───────────────┬──────────────────────────┬───────────────┘
                │ Authorization: Bearer    │ ciphertext, iv, digest,
                │ <JWT>                    │ server share only
                ▼                          ▼
┌──────────────────────────────────────────────────────────┐
│                    SPRING BOOT BACKEND                   │
│  SecurityFilterChain ── JwtAuthFilter                    │
│  Controllers ── Services ── Spring Data JPA repositories │
│  Clock bean   ·   @Scheduled worker (Phase 2)            │
└───────────────────────────────┬──────────────────────────┘
                                │ JDBC
                                ▼
┌──────────────────────────────────────────────────────────┐
│          POSTGRESQL (Flyway-managed schema)              │
│               users ───< vaults                          │
└──────────────────────────────────────────────────────────┘
```

### How the plan maps to Spring

| Plan piece | Spring Boot feature |
|-----------|---------------------|
| REST endpoints | `@RestController`, `@RequestMapping` |
| Business logic | `@Service`, `@Transactional` |
| Database access | Spring Data JPA (`JpaRepository`), `@Entity` |
| Schema versions | Flyway (`db/migration/V1__init.sql`) |
| Request validation | Jakarta Bean Validation (`@Valid`) |
| Error responses | `@RestControllerAdvice` + `ProblemDetail` |
| Login protection | Spring Security (`SecurityFilterChain`, `OncePerRequestFilter`) |
| Password storage | `PasswordEncoder` (BCrypt) |
| Time control | `Clock` bean |
| Background sweep (Phase 2) | `@Scheduled` + `@EnableScheduling` |
| Notifications (Phase 3) | `ApplicationEventPublisher`, `@EventListener`, `RestClient` |

---

## 5. Cryptographic Model

- **Encryption:** AES-256-GCM via Web Crypto, with a fresh random 96-bit IV per vault.
- **Key splitting:** Shamir Secret Sharing over GF(256), applied per key byte. Phase 1 uses **2-of-2**. For 2-of-2 this is mathematically equivalent to XOR splitting, but Shamir lets you extend to *k*-of-*n* later without redesigning the format.
- **Server stores:** `ciphertext`, `iv`, `payloadDigest`, `serverKeyShare`.
- **Server never sees:** plaintext, the full key, or Share B.
- **Share B transport (Phase 3):** URL fragment `#share=...`, which browsers do not send to the server.
- **Payload digest:** SHA-256 of the ciphertext bytes, shown as a fingerprint in the ledger. Integrity is actually enforced by GCM's authentication tag.
- **Known limits:** if Share B is lost, the vault is unrecoverable. Hand-rolled crypto is acceptable for learning but needs a real review before real use.

---

## 6. Security Principles (apply to every phase)

1. Every `/api/**` route except `/api/auth/**` requires a valid JWT.
2. Every vault query is scoped to the authenticated user. Other users' vaults return **404**, not 403.
3. API responses use DTOs. Entities are never returned directly.
4. Passwords are hashed with BCrypt. Plaintext passwords are never logged.
5. The JWT signing secret comes from the environment and the app **refuses to start** without it.
6. Tokens and keys are never written to `localStorage`. User-entered text is rendered with `textContent`, never `innerHTML`.
7. Secrets and shares never appear in logs or error messages.

---

## 7. Phase 1 Details: Auth, Vault CRUD, Browser Crypto

### 7.1 Goal and definition of done

Phase 1 is complete when all of the following are true:

- [ ] A user can register, log in, and receive a JWT.
- [ ] A logged-in user can encrypt a message in the browser and store a vault.
- [ ] The vault list shows only the user's own vaults and never includes ciphertext or the server share.
- [ ] The browser shows Share B once, with a **Local Decrypt Verifier** that proves the round trip works.
- [ ] A user can delete their own vault. Another user's vault ID returns 404.
- [ ] Flyway builds the schema from scratch on an empty database.
- [ ] Integration tests pass against a PostgreSQL Testcontainer.

### 7.2 Project setup

Generate the project at **start.spring.io** with:

- Project: Maven, Language: Java, Java version: 21
- Latest stable Spring Boot 4.x
- Dependencies (by display name): **Spring Web, Spring Data JPA, Spring Security, Validation, PostgreSQL Driver, Flyway Migration, Testcontainers**
- Add a JWT library by hand. `jjwt` is the most educational choice, so use the latest version on Maven Central. The alternative is Spring's built-in Nimbus support through the OAuth2 Resource Server starter.

Artifact names can differ between Spring Boot 3.x and 4.x, so let start.spring.io generate the `pom.xml` rather than copying one from an older tutorial.

**Local database** (`docker-compose.yml`):

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: aegisvault
      POSTGRES_USER: aegis
      POSTGRES_PASSWORD: aegis
    ports:
      - "5432:5432"
```

If you cannot run Docker, install PostgreSQL locally and start without Testcontainers.

### 7.3 Package layout

```
com.example.aegisvault
├── AegisVaultApplication.java
├── config/
│   ├── ClockConfig.java            # Clock bean
│   ├── JwtProperties.java          # @ConfigurationProperties("app.jwt")
│   └── SecurityConfig.java         # SecurityFilterChain, PasswordEncoder
├── auth/
│   ├── AuthController.java         # /api/auth/register, /login
│   ├── AuthService.java
│   ├── JwtService.java             # create + verify tokens
│   ├── JwtAuthFilter.java          # OncePerRequestFilter
│   └── dto/                        # RegisterRequest, LoginRequest, TokenResponse
├── user/
│   ├── User.java                   # @Entity
│   └── UserRepository.java
├── vault/
│   ├── Vault.java                  # @Entity
│   ├── VaultStatus.java            # enum ARMED, GRACE_PERIOD, RELEASED
│   ├── VaultRepository.java
│   ├── VaultService.java
│   ├── VaultController.java        # /api/vaults
│   └── dto/                        # CreateVaultRequest, VaultSummary
└── common/
    ├── ApiExceptionHandler.java    # @RestControllerAdvice -> ProblemDetail
    └── NotFoundException.java, ConflictException.java

src/main/resources
├── application.yml
├── db/migration/V1__init.sql
└── static/
    ├── index.html
    └── js/ app.js, api.js, crypto.js, shamir.js
```

### 7.4 Configuration (`application.yml`)

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/aegisvault
    username: ${DB_USER:aegis}
    password: ${DB_PASSWORD:aegis}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate      # Flyway owns the schema, Hibernate only checks it
  flyway:
    enabled: true

app:
  jwt:
    secret: ${JWT_SECRET}     # no default: the app fails to start if it is missing
    ttl-minutes: 30
```

Set `JWT_SECRET` to a random value of at least 32 bytes. Add a startup check in `JwtProperties` that rejects shorter secrets.

### 7.5 Database schema (`V1__init.sql`)

```sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email         VARCHAR(320) NOT NULL UNIQUE,      -- stored lowercase
    password_hash VARCHAR(100) NOT NULL,             -- BCrypt
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE vaults (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id               UUID         NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title                 VARCHAR(200) NOT NULL,
    ciphertext            TEXT         NOT NULL,     -- base64
    iv                    VARCHAR(64)  NOT NULL,     -- base64
    payload_digest        CHAR(64)     NOT NULL,     -- hex SHA-256 of ciphertext
    server_key_share      TEXT         NOT NULL,     -- base64url, Share A
    status                VARCHAR(20)  NOT NULL DEFAULT 'ARMED'
                          CHECK (status IN ('ARMED', 'GRACE_PERIOD', 'RELEASED')),
    check_in_interval_sec INTEGER      NOT NULL CHECK (check_in_interval_sec >= 60),
    grace_period_sec      INTEGER      NOT NULL CHECK (grace_period_sec >= 0),
    last_check_in_at      TIMESTAMPTZ  NOT NULL,
    check_in_deadline_at  TIMESTAMPTZ  NOT NULL,
    release_deadline_at   TIMESTAMPTZ  NOT NULL,
    created_at            TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX idx_vaults_user_id ON vaults(user_id);
```

Map `status` in JPA with `@Enumerated(EnumType.STRING)`.

### 7.6 API contract

| Method | Path | Auth | Request | Success | Errors |
|--------|------|------|---------|---------|--------|
| POST | `/api/auth/register` | none | `{email, password}` | `201 {id, email}` | `400` invalid, `409` email taken |
| POST | `/api/auth/login` | none | `{email, password}` | `200 {token, expiresInSec}` | `401` bad credentials |
| POST | `/api/vaults` | JWT | see below | `201` VaultSummary | `400`, `401` |
| GET | `/api/vaults` | JWT | none | `200 [VaultSummary]` | `401` |
| DELETE | `/api/vaults/{id}` | JWT | none | `204` | `401`, `404` not yours or missing |

**`CreateVaultRequest`:**

```java
public record CreateVaultRequest(
    @NotBlank @Size(max = 200) String title,
    @NotBlank @Size(max = 1_000_000) String ciphertext,
    @NotBlank @Size(max = 64) String iv,
    @NotBlank @Pattern(regexp = "^[0-9a-f]{64}$") String payloadDigest,
    @NotBlank @Size(max = 512) String serverKeyShare,
    @Min(60) @Max(31_536_000) int checkInIntervalSec,
    @Min(0) @Max(2_592_000) int gracePeriodSec
) {}
```

**`VaultSummary`** (response) contains `id, title, status, payloadDigest, checkInIntervalSec, gracePeriodSec, lastCheckInAt, checkInDeadlineAt, releaseDeadlineAt, createdAt`. It deliberately **omits** `ciphertext`, `iv` and `serverKeyShare`.

**Deadlines on create** (using the injected `Clock`):

```
lastCheckInAt       = clock.instant()
checkInDeadlineAt   = lastCheckInAt + checkInIntervalSec
releaseDeadlineAt   = checkInDeadlineAt + gracePeriodSec
status              = ARMED
```

**Error format:** return `ProblemDetail` (RFC 7807) from `ApiExceptionHandler` for validation errors (400), conflicts (409), not found (404) and unexpected errors (500, with no stack trace in the body).

### 7.7 Security configuration

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http, JwtService jwtService) throws Exception {
    JwtAuthFilter jwtFilter = new JwtAuthFilter(jwtService);   // not a @Component, see pitfall below
    http
        .csrf(csrf -> csrf.disable())                           // Bearer header, no cookies
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .exceptionHandling(e -> e.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
        .authorizeHttpRequests(a -> a
            .requestMatchers("/api/auth/**").permitAll()
            .requestMatchers("/api/**").authenticated()
            .anyRequest().permitAll())                          // static files
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
    return http.build();
}

@Bean
PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
```

**`JwtAuthFilter` flow:**
1. Read the `Authorization: Bearer <token>` header. If missing, continue the chain unauthenticated.
2. Verify the signature and expiry through `JwtService`. If invalid, continue unauthenticated, which ends in a 401.
3. Put an authentication holding the user ID (the token's `sub`) into `SecurityContextHolder`.
4. Continue the chain.

**JWT claims:** `sub` = user ID, `iat`, `exp`. Keep the TTL short (30 minutes).

**Common pitfall:** annotating a filter with `@Component` makes Spring Boot register it in the servlet chain as well, so it can run twice. Constructing it inside the security config avoids this.

In controllers, read the current user ID from the `Authentication` principal and **never** from the request body.

### 7.8 Browser crypto module (`crypto.js` and `shamir.js`)

**Encrypt and split flow:**
1. Generate a 256-bit AES-GCM key with `crypto.subtle.generateKey` (extractable) and a random 12-byte IV with `crypto.getRandomValues`.
2. Encrypt the UTF-8 plaintext. The result is the ciphertext with the GCM tag appended.
3. Export the raw key (32 bytes).
4. For each key byte `s`, pick a random byte `a` and compute shares at `x=1` and `x=2` over GF(256): `f(x) = s + a·x`.
5. Encode Share A and Share B as base64url, each with its `x` index as a prefix.
6. Compute `payloadDigest` = hex SHA-256 of the ciphertext bytes.
7. Send `{title, ciphertext, iv, payloadDigest, serverKeyShare, checkInIntervalSec, gracePeriodSec}` to `POST /api/vaults`.
8. Display **Share B once**, with a Copy button. It is never sent to the server and never stored.

**Local Decrypt Verifier:** the owner pastes Share B, and the page combines it with Share A (still in memory), rebuilds the key, decrypts, and shows the plaintext. This proves the zero-knowledge round trip before the owner closes the panel.

**Frontend rules:** hold the JWT in a module variable only (so a page refresh means logging in again), render all text with `textContent`, and show loading, empty and error states.

### 7.9 Build order (3 lines each)

**Step 1. Skeleton and database**
- Creates the project, Docker PostgreSQL, `application.yml` and `V1__init.sql`.
- Start the app and Flyway builds the tables; Hibernate validates them.
- You learn: project structure, externalized config, versioned migrations.

**Step 2. Entities and repositories**
- Maps `users` and `vaults` to Java classes and gives you query methods.
- `@Entity` classes plus `JpaRepository` interfaces, including `findByIdAndUserId`.
- You learn: JPA mapping, derived queries, why `open-in-view` is off.

**Step 3. Register and login**
- Creates accounts and issues JWTs.
- `AuthService` normalizes the email, hashes with BCrypt, and `JwtService` signs the token.
- You learn: `@Valid` DTOs, `PasswordEncoder`, `ProblemDetail` error handling.

**Step 4. Security filter chain**
- Blocks `/api/vaults` without a valid token.
- `SecurityFilterChain` plus `JwtAuthFilter` sets the authenticated user for each request.
- You learn: how a request travels through Spring Security.

**Step 5. Vault CRUD**
- Creates, lists and deletes the owner's vaults, computing deadlines with `Clock`.
- Controller → `VaultService` (`@Transactional`) → repository, mapping entities to DTOs.
- You learn: layered design, ownership checks, never leaking entities.

**Step 6. Frontend and browser crypto**
- Gives you a login form, a vault composer, a ledger table and the decrypt verifier.
- Static files served by Spring call the API with `fetch` and a Bearer header.
- You learn: how Spring serves static content and why zero-knowledge lives in the browser.

**Step 7. Integration tests**
- Proves the whole stack works against a real database.
- `@SpringBootTest` with a Testcontainers PostgreSQL and `MockMvc` or `RestClient`.
- You learn: realistic testing and test data isolation.

### 7.10 Test checklist

- **Unit:** `JwtService` rejects a tampered token, an expired token and a wrong-secret token.
- **Auth:** duplicate email returns 409; weak password returns 400; wrong password returns 401.
- **Security:** `/api/vaults` without a token returns 401.
- **Isolation:** user B cannot list, see or delete user A's vault (delete returns 404).
- **Privacy:** the `GET /api/vaults` response JSON contains no `ciphertext`, `iv` or `serverKeyShare` fields.
- **Deadlines:** with a fixed `Clock`, `checkInDeadlineAt` and `releaseDeadlineAt` are computed exactly.
- **Migration:** the app starts on an empty database and Flyway applies `V1`.

### 7.11 Known Phase 1 limitations (by design)

- No password reset, email verification, refresh tokens or login rate limiting.
- Refreshing the page logs the user out because the token lives in memory only.
- Vaults stay `ARMED` forever, because check-ins and escalation arrive in Phase 2.
- There is no beneficiary access yet. Share B exists only on the owner's screen.

### 7.12 Next: Phase 2 preview

Add `POST /api/vaults/{id}/check-in`, a `@Scheduled` sweep that moves overdue vaults through `GRACE_PERIOD` to `RELEASED`, deadline evaluation on read, a mutable test `Clock` for time-warp tests, and an append-only audit table. The Phase 1 `Clock` bean and deadline columns are already in place for this.
