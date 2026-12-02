# Java test instructions

Mirror the production feature packages and use the module’s configured test framework and database strategy.

## Red–green–refactor

1. **Red.** Write a focused test for one observable behavior. For a bug, reproduce it through the affected entry point. For a refactor, add a characterization test when existing coverage misses behavior you need to preserve. Run the new test and confirm it fails for the reason you expect before changing behavior. For characterization tests, confirm they pass against the current implementation.
2. **Green.** Make the smallest production change that satisfies the test. Rerun the focused test and the nearby tests.
3. **Refactor.** Improve naming, remove duplication, and simplify responsibilities while preserving behavior. Rerun the tests after refactoring. Repeat for the next meaningful case, then run the project's broader verification.

Use the project's test framework and conventions. Name tests for the scenario and expected result, arrange only the data they need, and assert observable results or side effects. Use parameterized tests when multiple inputs exercise the same rule. Keep unit tests fast and deterministic by controlling time, randomness, and external dependencies. Use real domain objects where practical and test doubles at I/O boundaries. Add integration tests when the change depends on behavior such as database constraints, transactions, serialization, migrations, or framework wiring. A skipped test or a failure caused by test setup does not establish the intended behavior.

## Turn acceptance criteria into tests

| Risk | Test evidence |
| --- | --- |
| Invalid input or boundary value | The expected outcome at the boundary, plus a nearby valid value when informative. |
| Persisted legacy data | An existing record still loads and supports the operations promised by the contract. |
| Partial failure or retry | The operation leaves consistent state and repeats only the effects its contract permits. |
| Concurrency | Controlled overlap exercises the shared invariant. Use synchronization primitives or a database transaction boundary so the test can reproduce the timing. |
| Public contract change | The consumer-visible status, payload, or published event matches the contract. |

For example, to reject zero-quantity orders, first run a test that expects the domain rejection and verifies that persistence is skipped. Confirm it fails for the missing rule. Add the validation where the order invariant is enforced, rerun the test, and check a valid quantity still succeeds. If HTTP exposes the failure, verify its public error shape at the web boundary.

## Interpret results before reporting

Confirm the runner actually selected the test. A missing fixture, unexpected mock interaction, or compile error may need correction before the test can demonstrate the intended failure. Record baseline failures separately from failures introduced by the patch. Report which checks passed, failed, or could not run, with the command and the specific reason.

## Select the narrowest Spring test that proves the behavior

- Unit-test service rules without an application context. Construct the real service implementation and substitute its I/O collaborators. If the project uses Mockito injection, target a concrete implementation. Cover relevant success and rejection paths, including whether persistence is skipped after validation fails.
- Use an MVC slice such as the project’s configured `@WebMvcTest` setup to check binding, validation, status codes, authorization, and response bodies. Use a persistence slice such as `@DataJpaTest` for custom queries or mappings. Use a database-backed integration test when dialect, constraints, or migrations affect the outcome.
- Use a full application test when the behavior depends on interactions across Spring configuration, filters, transactions, or other components that a slice leaves out. Follow the test dependencies and mock-bean annotations configured in the target module.

## Verify changes at the boundary that owns them

| Change | Evidence to capture |
| --- | --- |
| Authorization | An allowed request and a denied request, with the configured identity and filter chain when relevant. |
| Database constraint or migration | Behavior against the project’s database dialect. Exercise a representative upgrade when migration history matters. |
| Transaction rollback | Check durable state after the failing operation ends. A test-level transaction can hide missing application transaction behavior. |
| Outbound HTTP or asynchronous work | Assert the observable request or eventual effect using a controlled dependency or bounded wait. Check timeout, retry, or context propagation when touched. |
| Error observability | Verify that the client receives the agreed error shape and that the same failure can be correlated in logs without exposing sensitive fields. |
