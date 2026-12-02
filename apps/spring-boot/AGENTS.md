# Spring Boot module instructions

This file applies to the Spring Boot module rooted here. Follow the repository-wide planning, clarification, readiness, implementation, and verification workflow. Read the applicable child instructions before editing each path.

- [`src/main/java/`](src/main/java/AGENTS.md) contains production Java code and defines feature boundaries.
- [`src/main/resources/`](src/main/resources/AGENTS.md) owns runtime configuration and any migration sources.
- [`src/test/java/`](src/test/java/AGENTS.md) contains Java tests and defines the test conventions for this module.

## Verify from the build root

After adopting these instructions, use the target project’s configured JDK, wrapper, CI profiles, and test prerequisites. Run commands from the directory containing the wrapper. The following are examples for projects with standard test configuration. Replace class names and module selectors with values from the target project.

| Stage | Maven example | Gradle example |
| --- | --- | --- |
| Confirm toolchain | `./mvnw -v` | `./gradlew --version` |
| Focused test in a single module | `./mvnw -Dtest=ExampleServiceTest test` | `./gradlew test --tests 'com.example.ExampleServiceTest'` |
| Finish a single-module change | `./mvnw verify` | `./gradlew check` |
| Finish a change from a multi-module root | `./mvnw -pl apps/spring-boot -am verify` | `./gradlew :apps:spring-boot:check` |

Check which tasks and profiles actually run integration tests, formatting, and static analysis. For example, use a separate Spotless check only if the project configures Spotless and its verification task does not already cover it. Start any configured database or container prerequisites before the relevant integration checks.

- For an internal change, run the focused test and the affected module’s configured checks.
- For a public contract or shared dependency change, also run the affected consumer or dependent module checks.
- For a change spanning an endpoint and storage, check API compatibility, migration or configuration behavior, and persistence together.
