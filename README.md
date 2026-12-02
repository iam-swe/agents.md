# Java Coding Agent Guide

[AGENTS.md](AGENTS.md) defines the shared workflow for planning, clarification, implementation readiness, coding, and verification. The nested instruction files contain the Java design, Spring Boot, migration, and TDD rules for their directories.

To adopt the hierarchy, copy the root and scoped instruction files to the corresponding paths in your repository. Replace the sample build commands with commands verified against your CI. Record the working directory, module selectors, prerequisite services, generated paths, and dependency rules that apply to your repository.

## Nested Spring Boot instructions

This repository keeps shared instructions at the root and scoped instructions alongside the paths they govern. The [Spring Boot module guide](apps/spring-boot/AGENTS.md) applies throughout `apps/spring-boot/`. The three source-set guides add rules for production Java, runtime resources, and tests.

```text
AGENTS.md
└── apps/
    └── spring-boot/
        ├── AGENTS.md
        └── src/
            ├── main/
            │   ├── java/AGENTS.md
            │   └── resources/AGENTS.md
            └── test/
                └── java/AGENTS.md
```

For example, when editing a controller and its test, read the root and module instructions for both. Apply the production Java instructions to the controller and the test instructions to the test. For a conflicting directory-specific rule, use the closest applicable file. Verify how your coding agent discovers nested instructions.

## Sources

- [AAIF’s Writing an effective AGENTS.md](https://aaif.io/blog/writing-an-effective-agents-md)
- [José Antonio López’s Java and Spring Boot guide](https://josealopez.dev/en/blog/agents-md-java-spring-boot)
