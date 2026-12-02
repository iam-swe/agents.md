# Production Java instructions

Start from an existing feature with similar requirements. For behavior changes, follow the scoped instructions for the corresponding test package.

## Java design and style

| Principle | Apply it in Java |
| --- | --- |
| **Single responsibility** | Give each class a cohesive responsibility. Keep business rules with the objects or services that own them and keep transport and persistence details at their respective boundaries. |
| **Open/closed** | Use a strategy or interface when real variation calls for an extension point. Keep a cohesive rule in one place when it has only one implementation and no clear need for substitution. |
| **Liskov substitution** | Preserve the contract for every implementation, including input expectations, return values, and failure behavior. Test the shared contract when several implementations need to be interchangeable. |
| **Interface segregation** | Define interfaces around what their callers need. Keep unrelated capabilities out of the same contract. |
| **Dependency inversion** | When business logic needs I/O, depend on a contract that expresses the application's needs. Supply the implementation at the composition boundary, typically through constructor injection. |

- **Encapsulation.** Keep mutable state private and expose operations that enforce domain invariants. Prefer immutable values where practical and avoid exposing mutable collections.
- **Abstraction.** Name types and methods for domain concepts. Use an interface or abstract class when it expresses a meaningful shared contract.
- **Polymorphism.** Let callers use a common contract when behaviors vary. Keep implementations consistent with that contract.
- **Inheritance and composition.** Use inheritance for a genuine subtype relationship with substitutable behavior. Use composition to combine or reuse behavior without coupling unrelated types.

Follow the project's package structure and reuse existing capabilities where they fit. Validate inputs at system boundaries and enforce domain invariants in the domain model. Handle exceptions at the layer that can recover or translate them, preserve their causes, and keep secrets out of logs. Keep public APIs and stored data compatible unless the request changes their contract. Keep dependency changes and new abstractions tied to a concrete need.

## Java conventions

Use the formatter and static-analysis tools configured by the project. Keep formatting changes within the affected files. Follow nearby conventions for `var`, `final`, annotations, records, and builders. Use named values for domain constants and immutable types for related parameters when they represent a single concept. If the project uses Lombok, prefer targeted annotations so generated setters or equality methods do not accidentally change the type’s contract.

## Model contracts and failure explicitly

- Give identifiers, amounts, and state transitions domain types when their rules recur. Centralize validation at the construction or transition point. Keep equality and hashing consistent, particularly for values used as map keys or in sets.
- Distinguish absence, rejection, and infrastructure failure in return values and exceptions. Preserve exception causes when translating errors. Use try-with-resources when the code owns a closeable resource.
- Make units, time zones, and rounding explicit when they affect results. Inject a clock for time-dependent rules when the project supports it. Prefer immutable snapshots when exposing internal collections.
- Keep mutable state out of shared service instances. When an invariant spans threads or processes, enforce it at the boundary that can make it atomic. A database uniqueness constraint can protect against concurrent inserts that both pass an application-level existence check.
- Apply SOLID to the change at hand. For example, keep a single shipping rule cohesive. When a second shipping policy needs a different algorithm, put the variation behind a shared contract and test that every policy honors its input and failure semantics.

## Spring Boot architecture and HTTP

In a feature-layered module, trace the request from controller to application service to persistence and back through the response mapper. Controllers may call the application service and use DTOs and mappers. Services own orchestration and may use their own persistence boundary. Cross-feature access goes through a published service or contract. Keep dependencies acyclic. Use explicit intermediate variables when separating validation, mapping, and calls makes failures easier to locate.

Apply this guide to Spring Boot modules. Follow the target project’s package structure and the Spring APIs supported by its pinned version.

- **Feature boundaries.** In feature-oriented projects, keep controllers, application services, domain models, persistence, and mapping within the owning feature. Call another feature through its published service or contract. Keep domain rules independent of HTTP, and keep a separate domain model free of persistence annotations where that separation already exists.
- **Controllers.** Bind and validate request DTOs, delegate business decisions to the service, and map to a response DTO with the status defined by the API contract. Keep repository access and existence checks in the service. Verify pagination, supported sort fields, and PATCH semantics against the contract.
- **Services and persistence.** Use constructor injection. Keep transaction scope around application operations that require it, and preserve the project’s conventions for read-only operations. In a Spring Data module, use repository interfaces for persistence. Add a custom query or implementation when the use case requires it and cover its behavior.
- **Annotations and configuration.** Apply Bean Validation at the input boundary. Bind related application settings with validated configuration properties where supported. Follow the project’s Spring Security policy and test authorization at the boundary that enforces it.
- **Mapping.** Keep mapping free of I/O. Preserve identifiers, nullability, and defaults deliberately. Distinguish omitted PATCH fields from explicit nulls when the API does. Use the mapper style already established in the feature. For a generated mapper, change its declaration or configuration and run the normal build generation step. For PATCH, test omitted, explicitly null, and supplied values only where the contract distinguishes them.
- **Errors.** Translate application failures to HTTP centrally. Where the project uses Spring’s `ProblemDetail`, keep the status, media type, and fields consistent across controller, MVC, and security errors. Keep stable error codes separate from diagnostic text where the API defines codes. Apply the same response mapping to security filter failures when they share the public error contract. Include a trace identifier when that contract allows it. Log a failure at the boundary that owns handling it.

### Transactions and retries

- Place transactions around the application operation that must succeed or roll back as a unit. When relying on Spring’s proxy-based transaction management, verify that the real call crosses the proxy and that the relevant failure triggers rollback. Use an integration test when rollback matters.
- Model retry semantics explicitly for requests, jobs, or messages that may be processed twice. Where the contract requires deduplication, enforce it at a durable boundary. Consider the result of a failure between the database commit and an external side effect.
- Keep request binding, domain validation, and persistence constraints aligned. When adding a constraint, identify how legacy rows and concurrent writes will behave and map expected conflicts to the agreed API response.

## Logging and trace correlation

- Use parameterized log messages and the project’s log levels and correlation fields. Record identifiers only when approved for logging. Keep credentials, tokens, and sensitive payloads out of logs. Derive user identifiers from verified identity, never from arbitrary headers.
- Where tracing is configured, use the project’s instrumented HTTP client and context-aware executor. Verify trace propagation across outgoing HTTP and asynchronous work when changing those paths. Use the existing framework-provided client builder when it supplies instrumentation. Check configured propagation at both boundaries and ensure reused threads restore or clear logging context after work completes.
- Keep metric tags bounded. Use request or trace IDs in the configured correlation fields instead of metric tags. Verify that applicable error responses remain correlatable without exposing exception internals.
