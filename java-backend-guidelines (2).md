# Enterprise Java Backend Engineering Guidelines (Principal / Architect Edition)

> **Document Status:** Canonical Engineering Standard  
> **Target Runtime:** Java 21 LTS (or Java 25 LTS) | Spring Boot 3.4+ / 4.x  
> **Architectural Paradigm:** Clean Architecture (Hexagonal / Ports & Adapters) + Domain-Driven Design (DDD) + Repository Pattern  
> **Authoring Perspective:** Principal Software Architect (18+ Years Enterprise & Distributed Systems Experience)

---

## 1. Architectural Philosophy: Clean Architecture & Repository Pattern

Traditional N-Tier (Controller -> Service -> Repository) architectures inevitably decay into anemic domain models and tightly coupled monoliths where database schemas dictate business logic. All enterprise services MUST enforce **Clean Architecture (Ports & Adapters)** combined with a strict **Domain-Oriented Repository Pattern**.

### 1.1 The Dependency Rule (Concentric Layers)
Source code dependencies MUST ONLY point **inward**. Inner circles know nothing about outer circles (frameworks, databases, HTTP, message brokers).

```text
+-------------------------------------------------------------------+
|  Infrastructure & Delivery Layer (Adapters)                       |
|  (REST Controllers, JPA Entities, Kafka Consumers, Redis, S3)     |
|  +-------------------------------------------------------------+  |
|  |  Application Layer (Use Cases & Ports)                      |  |
|  |  (Command/Query Handlers, Input/Output Ports, Tx Boundaries) |  |
|  |  +-------------------------------------------------------+  |  |
|  |  |  Enterprise Business Rules (Pure Domain Core)         |  |  |
|  |  |  (Aggregates, Entities, Value Objects, Domain Events) |  |  |
|  |  +-------------------------------------------------------+  |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

#### Layer Responsibilities & Strict Rules:
1. **Domain Layer (`domain`):**
   * **Zero Framework Dependencies:** No `org.springframework.*`, no `jakarta.persistence.*`, no Jackson annotations. Pure Java 21 only.
   * **Rich Domain Models:** Business invariants live inside Aggregates and Value Objects—never in "Manager" or "Helper" services.
   * **Value Objects:** Use Java `record`s with compact constructors for self-validation (e.g., `Money`, `EmailAddress`, `OrderId`).
2. **Application Layer (`application`):**
   * **Use Cases (Input Ports):** Express explicit business intent via fine-grained interfaces (`CreateOrderUseCase`, `ApproveLoanUseCase`) rather than bloated CRUD services (`OrderService` with 40 methods).
   * **Output Ports (SPI):** Define interfaces for external needs (`OrderRepository`, `PaymentGatewayPort`, `DomainEventPublisher`).
   * **Transaction Boundaries:** `@Transactional` belongs strictly on Application Use Case implementations, never on Controllers or Repositories.
3. **Infrastructure & Adapters Layer (`infrastructure`):**
   * **Primary/Driving Adapters (`adapter.in`):** REST Controllers, GraphQL Resolvers, Kafka/RabbitMQ Listeners, Scheduled Jobs. They translate external payloads into Application Commands/Queries.
   * **Secondary/Driven Adapters (`adapter.out`):** JPA Persistence Adapters, External HTTP Clients, Outbox Publishers.

### 1.2 The Repository Pattern: Domain Collection vs. ORM Leak
A Repository is **not** a thin wrapper around a SQL table; it is an abstraction of an **in-memory collection of Aggregate Roots**.

* **Aggregate Root Rule:** Create **one Repository interface per Aggregate Root**. Never create repositories for child entities (e.g., `OrderLineItemRepository` is forbidden; line items are loaded and persisted exclusively through `OrderRepository`).
* **Domain Interface vs. Infrastructure Implementation:**
  * The interface (`com.org.service.order.domain.port.out.OrderRepository`) lives in the **Domain/Application** layer and accepts/returns pure **Domain Aggregates** (`Order`, `OrderId`).
  * The implementation (`OrderJpaPersistenceAdapter`) lives in the **Infrastructure** layer, wraps Spring Data JPA (`SpringDataOrderJpaRepository`), and maps between `Order` (Domain) and `OrderJpaEntity` (Persistence).
* **Persistence Model Separation:** Never annotate Domain Aggregates with `@Entity`. Separate `Order` (rich domain behavior, invariant enforcement) from `OrderJpaEntity` (ORM mapping, dirty tracking, foreign keys).

```java
// 1. Domain Port (Pure Java - No Spring/JPA imports)
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    Order save(Order order);
    boolean existsByExternalReference(ExternalRef ref);
}

// 2. Infrastructure Adapter (Translates Domain <-> JPA Entity)
@Repository
@RequiredArgsConstructor
class OrderJpaPersistenceAdapter implements OrderRepository {
    private final SpringDataOrderJpaRepository jpaRepository;
    private final OrderPersistenceMapper mapper;

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaRepository.findWithItemsById(id.value())
                            .map(mapper::toDomain);
    }

    @Override
    public Order save(Order order) {
        OrderJpaEntity entity = mapper.toEntity(order);
        OrderJpaEntity saved = jpaRepository.save(entity);
        return mapper.toDomain(saved);
    }
}
```

### 1.3 Package Structure (Package-by-Feature + Clean Architecture)
Group by **Bounded Context / Feature** first, then separate by Clean Architecture layers inside each context.

```text
com.enterprise.billing
├── shared/                             # Shared Kernel (Money, DomainEvent, BaseException)
├── invoice/                            # Bounded Context: Invoice
│   ├── domain/
│   │   ├── model/                      # Invoice (Aggregate Root), LineItem, InvoiceStatus
│   │   ├── valueobject/                # InvoiceId, TaxRate, CurrencyCode
│   │   ├── event/                      # InvoiceIssuedEvent, InvoicePaidEvent
│   │   └── exception/                  # InvalidInvoiceStateException
│   ├── application/
│   │   ├── port/
│   │   │   ├── in/                     # IssueInvoiceUseCase, GetInvoiceQuery
│   │   │   └── out/                    # InvoiceRepository, TaxCalculationPort
│   │   ├── command/                    # IssueInvoiceCommand (Immutable Record)
│   │   └── service/                    # IssueInvoiceService (Implements Input Port)
│   └── infrastructure/
│       ├── adapter/
│       │   ├── in/web/                 # InvoiceController, Request/Response DTOs, WebMapper
│       │   ├── in/messaging/           # PaymentConfirmedKafkaConsumer
│       │   └── out/persistence/        # InvoiceJpaEntity, SpringDataInvoiceRepo, InvoiceJpaAdapter
│       └── config/                     # Bean wiring for pure domain/application classes
└── ArchitectureFitnessTest.java        # ArchUnit enforcement tests
```

### 1.4 Automated Governance via ArchUnit
Architectural guidelines fail without automated CI enforcement. Every repository MUST include **ArchUnit** tests failing the build on violations:
* `domain..` MUST NOT depend on `application..`, `infrastructure..`, `org.springframework..`, or `jakarta.persistence..`.
* `application..` MUST NOT depend on `infrastructure..` or `adapter..`.
* `adapter.in..` MUST NOT directly call `adapter.out..` or `SpringData*Repository` interfaces.
* Controllers MUST NOT inject Repositories directly; they must only depend on Input Ports (`*UseCase`, `*Query`).

---

## 2. Modern Java 21+ Standards & Project Loom

### 2.1 Language Idioms & Immutability
* **Records for Data Carriers:** Mandatory for Commands, Queries, API DTOs, Value Objects, and Domain Events. Use compact constructors to enforce non-null and domain invariants at construction time.
* **Sealed Interfaces for State Machines & Results:** Model finite domain states and expected business outcomes using `sealed interface` + `permits` combined with exhaustive `switch` pattern matching (eliminating default branches that hide unhandled states).
* **Null Safety:** Never return `null` from a method returning a collection (return `List.of()`) or a single lookup (return `Optional<T>`). Never use `Optional<T>` as a method parameter or entity/record field.

### 2.2 Project Loom (Virtual Threads) Rules
When `spring.threads.virtual.enabled=true` is active:
* **Prevent Carrier Thread Pinning:** Do **NOT** use `synchronized` blocks or methods around blocking I/O (JDBC calls, HTTP client invocations, file I/O). Replace `synchronized` with `java.util.concurrent.locks.ReentrantLock`.
* **Never Pool Virtual Threads:** Virtual threads are cheap ephemeral tasks, not pooled resources. Never wrap `Executors.newVirtualThreadPerTaskExecutor()` inside a bounded thread pool; use semaphores (`java.util.concurrent.Semaphore`) to rate-limit downstream concurrency.
* **ScopedValue over ThreadLocal:** Prefer `ScopedValue` over `ThreadLocal` for passing correlation IDs, tenant context, and security principals across virtual threads to prevent memory leaks and high footprint.

---

## 3. API Design, Contracts & Error Handling

### 3.1 Contract-First REST Standards
* **OpenAPI 3.1 Specification:** Define API specs prior to implementation. Generate server interfaces and DTOs or validate builds against breaking schema changes.
* **Strict DTO Isolation:** Never leak `domain.model.*` or `persistence.*Entity` classes through REST controllers. Use dedicated `Request` and `Response` records mapped via MapStruct (`unmappedTargetPolicy = ReportingPolicy.ERROR`).
* **Idempotency:** All state-mutating `POST` and `PATCH` endpoints (payments, order creation, ledger transfers) MUST require an `Idempotency-Key` header backed by distributed atomic storage (Redis/Postgres unique constraint) returning the cached response on duplicate retries.

### 3.2 Standardized Error Responses (RFC 9457)
All HTTP 4xx/5xx responses MUST adhere to **RFC 9457 (`application/problem+json`)** via `@RestControllerAdvice`:
* Map Domain Exceptions (`InvalidInvoiceStateException`) to `422 Unprocessable Entity` or `409 Conflict`.
* Map Validation Failures (`MethodArgumentNotValidException`) to `400 Bad Request` with field-level `errors` extensions.
* **Zero Stack Trace Leakage:** Never expose internal class names, SQL states, or stack traces in production payloads; attach `traceId` for log correlation.

---

## 4. Persistence, Data Integrity & Zero-Downtime Migrations

### 4.1 Hibernate & JPA Guardrails
* **Disable OSIV:** `spring.jpa.open-in-view=false` is mandatory in every service. Lazy loading in the web layer is a critical architectural defect.
* **Eliminate N+1 Queries:** Use explicit `@EntityGraph` or `JOIN FETCH` inside JPA repositories when loading aggregate graphs. Enable `hibernate.default_batch_fetch_size=32` as a safety net.
* **CQRS Read Projections:** For complex search screens, dashboards, and reporting queries, **bypass full Aggregate reconstruction**. Query directly into flat DTO projections (`SELECT new com.org...SummaryDto(...)`) via a dedicated Query Adapter (`InvoiceReadQueryAdapter`).
* **Optimistic Locking:** Every mutable JPA Entity MUST include a `@Version` column to prevent lost updates under concurrent writes.

### 4.2 Connection Pooling & Database Migrations
* **HikariCP Sizing:** Size connection pools based on database CPU cores and disk IOPS (`pool_size = (core_count * 2) + effective_spindle_count`), typically **10–25 connections per instance**, NOT hundreds.
* **Expand-and-Contract Migrations:** Manage all DDL via Flyway/Liquibase. Never execute destructive DDL (`DROP COLUMN`, `RENAME COLUMN`, `ALTER TYPE`) in a single release:
  1. *Expand:* Add new nullable column / table; dual-write in application.
  2. *Migrate:* Backfill historical rows in throttled batches.
  3. *Contract:* Switch reads to new column; drop legacy column in a subsequent deployment.

---

## 5. Distributed Systems, Resilience & Observability

### 5.1 Resilience & Fault Tolerance
* **Explicit Timeouts Everywhere:** Every HTTP client, gRPC stub, Redis call, and JDBC query MUST configure explicit connection and read/socket timeouts. Infinite defaults cause cascading thread exhaustion.
* **Resilience4j Policies:** Wrap external calls with Circuit Breakers, Bulkheads, and Exponential Backoff + Jitter retries (retry ONLY on idempotent operations and transient network/503 errors—never retry `400`/`401`/`422`).

### 5.2 Transactional Outbox Pattern
Never publish events directly to Kafka/RabbitMQ inside a database transaction (dual-write problem).
1. Persist the Domain Aggregate and serialize the `DomainEvent` into an `outbox_events` table within the **same local ACID transaction**.
2. A background relay (Debezium CDC or polling publisher with `FOR UPDATE SKIP LOCKED`) publishes events asynchronously with at-least-once delivery.
3. All consumers MUST be **idempotent**, tracking processed `event_id`s in a deduplication table.

### 5.3 Observability (OpenTelemetry)
* **Three Pillars:** Instrument all services with OpenTelemetry for distributed tracing (`traceparent`), RED metrics (Rate, Errors, Duration), and structured JSON logging.
* **PII Redaction:** Never log raw JWTs, passwords, API keys, SSNs, or full credit card numbers. Enforce masking at the Logback converter level.

---

## 6. Testing Strategy & Quality Gates

Follow the **Testing Trophy** rather than an over-mocked unit pyramid:

1. **Domain Unit Tests (Fast, Zero Spring Context):**
   * Test Aggregates, Value Objects, and Domain Services in pure JUnit 5 + AssertJ. Verify every business invariant and state transition edge case.
2. **Application Use Case Tests:**
   * Test Use Case orchestration using **in-memory Fake Repositories** (implementing the `OrderRepository` port) rather than brittle Mockito stubbing chains.
3. **Persistence & Integration Tests (Testcontainers):**
   * Use `@DataJpaTest` and `@SpringBootTest` backed by real **Testcontainers** (PostgreSQL, Kafka, Redis). Never use H2 in-memory databases; H2 masks PostgreSQL/MySQL dialect, locking, and index behaviors.
4. **Architecture Fitness Tests:**
   * Run ArchUnit on every PR to guarantee Clean Architecture layer boundaries and Repository encapsulation remain intact.
