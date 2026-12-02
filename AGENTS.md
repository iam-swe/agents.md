# Java Coding Agent Guide

Use this guide when planning, implementing, and verifying changes to a Java application. Read any applicable `AGENTS.md` files in the target module before editing. Use the target project’s pinned JDK, build wrapper, and CI configuration. This repository is an instruction template. For changes to these files, review the Markdown, check relative links, and walk through the affected scopes. Java build commands apply after adoption in an application repository.

## Apply directory-specific instructions

Read the root instructions, then check for an `AGENTS.md` in each ancestor directory of the files you will edit. Keep broader instructions in force and use the closest file to resolve a directory-specific conflict. Follow explicit user instructions where they override repository guidance. For changes across directories, check each path separately. For work under [`apps/spring-boot/`](apps/spring-boot/AGENTS.md), read its module instructions and the applicable source-set instructions. The [repository hierarchy](README.md#nested-spring-boot-instructions) shows each scope.

## 1. Draft the plan

1. Trace the behavior through its normal entry point, callers, and existing tests. Check the build files, CI configuration, and toolchain settings for the supported JDK, modules, and verification commands.
2. Turn the request into observable acceptance criteria. Identify relevant success, boundary, and failure cases. Check compatibility with callers and existing data. For changes that touch persistent state or external systems, consider partial failure, retries, and concurrency.
3. Outline the smallest sequence of changes that can deliver the behavior. For each step, name the test that will drive it and the code or boundary likely to change. Keep the plan proportional to the task. List assumptions and open decisions.
4. Run the relevant existing tests when practical to establish a baseline. Record any failures you can verify were present before the change.

## 2. Ask the user clarifying questions

Check the request, repository, and existing tests for answers first. If a decision still affects expected behavior, scope, API compatibility, stored data, or an irreversible action, share the relevant part of the draft plan and ask a specific question. Explain the consequence of each plausible option and give a recommendation when the evidence supports one.

Wait for the user's answer before starting implementation when the decision is required. Continue independent investigation while waiting. If the remaining assumptions are low-risk and reversible, state them and proceed to the readiness check.

For example, an API change requests a shorter maximum order note. Existing orders can have longer notes. Ask whether an unrelated edit to such an order should succeed. Allowing it requires validation of changed fields and a regression test for legacy records. Rejecting it can block edits until the note is shortened. Record the answer and update the acceptance examples before writing the affected test.

## 3. Confirm implementation readiness

Update the plan with the user's answers. Before editing source or tests, confirm that you can:

- Describe the agreed behavior and how each acceptance criterion will be verified.
- Identify the affected entry point, dependencies, and contracts that must be preserved.
- Name the first check and its expected result. Use a failing test for a behavior change, a passing characterization test when needed for a refactor, or a relevant documentation check for a prose change.
- Account for any unresolved decisions and any limits on verification.

| State | Evidence | Action |
| --- | --- | --- |
| Ready | The contract, first check, affected boundaries, and verification approach are known. | Summarize the plan and implement. |
| Ready with assumptions | Remaining choices are local and reversible, with no effect on the agreed contract. | State the assumptions and implement. |
| Investigation needed | Repository evidence is missing or inconsistent. | Read the relevant callers or run a focused baseline check, then reassess. |
| User decision needed | Plausible answers change observable behavior, compatibility, or approved scope. | Ask and wait before implementing the affected behavior. |

Use evidence from the repository and the user’s answers to select a state. Reassess if a test exposes an unclear requirement or the scope changes. Carry material decisions into the acceptance criteria and final report.

## 4. Implement the plan

Use red–green–refactor for behavior changes. Preserve existing contracts outside the agreed scope. When a published API and its consumers change together, settle the contract first, then verify the implementation and consumers against it.

## 5. Verify and report

Run the focused test, affected module checks, and any broader checks required by shared changes or CI. Use the target module’s instructions to select commands. Review the diff against the acceptance criteria. Report the behavior delivered, exact commands and outcomes, and any remaining verification gaps.

## Maintain the instruction hierarchy

- Record facts that affect edits. Identify the canonical implementation to follow, module ownership, allowed dependency direction, and shared contracts that require cross-module checks.
- For each required check, record the working directory, command, prerequisites, and when it applies. Use the focused test for iteration, the affected module’s checks for completion, and broader checks when shared behavior changes or CI requires them.
- For generated or protected paths, name the path, the editable source, and the command that regenerates outputs. Record any project-specific approval boundaries and the checks that enforce them.
- Keep cross-project instructions in the root. Add a nested `AGENTS.md` alongside a real module when that module has different commands, dependencies, or ownership rules. Verify how the tools your team uses discover and combine instructions.
- Link to existing authoritative docs or configuration. Keep credentials outside the guide. Revisit instructions when paths or commands change, and turn recurring review corrections into specific guidance or automated checks.

## Coordinate larger changes

Use a short spec for work that needs a durable handoff. Record scope, acceptance examples, open questions, resolved decisions, and the test plan in the project’s existing spec location. For consequential design decisions, record the choice, the constraint that drove it, the tradeoff, and the evidence. Cite the relevant contract, project reference, or primary framework documentation.

If the task calls for delegation, give each agent one role and a clear scope. The main agent owns user questions and integrates the work. Reviewers report evidence and findings to the implementer. Use a separate verification pass for significant changes and report each gate’s outcome. Follow the project’s rules and user authorization for commits, pushes, and deployments.

## Review changes to agent instructions

- Check each command against CI or the project’s build configuration. Record the module, directory, and prerequisites where they affect execution.
- Walk through representative tasks after changing routing. Verify the ancestor files applied to a controller, its test, and a migration. Check that a resource-only edit does not pick up test or production Java instructions.
- Update the closest applicable instructions when a module boundary or generated source path changes. Remove stale links and replace duplicate rules with a pointer to the authoritative source.
