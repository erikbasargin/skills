---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

## Glossary

Use "codebase-design" skill vocabulary and the project glossary (when available).

**Refactoring**: A process of restructuring, changing and altering existing code while preserving its observable behavior. Treat it as an investment in future change.

**Red state**: A state of a system under test that fails on the intended test and assertion. A red test is a signal that the implementation does not yet satisfy the expected behavior. At red state add only enough scaffold for the test to compile and execute. A missing type, compile error, crash, setup failure, unrelated regression, or globally red suite is not an acceptable red state.

**Green state**: A state of system under test that passes all its tests. All green test is a signal that the implementation satisfies the expected behavior. The green state requires zero failures, zero unexpected skips or not-run tests. Also, requires to follow all formatting and linting rules if the project has them.

## Workflow

1. **Establish the slice.** Use the prompt, ticket, or spec to identify one verifiable outcome. If several plausible starting slices would deliver materially different outcomes, recommend one and resolve the choice with the user before editing.
2. **Prepare the test list.** List the scenarios for the slice and identify any tests that already cover them. For a single clear scenario, proceed directly to seam selection. When several scenarios are settled and their order leaves the delivered outcome unchanged, choose the order yourself. If an expected outcome is ambiguous, record the open question and ask the user about that outcome. While waiting, continue with independent, settled scenarios through approved seams.
3. **Confirm test seams.** Reuse seams the user approved in the ticket, spec, or conversation. For each proposed seam, including an existing public interface proposed for testing for the first time, name the interface and summarize what testing through it catches and misses. Wait for approval before writing a test through it. Seek renewed approval when the interface or what the test observes changes. Fixture cleanup that preserves both can proceed. Consult the codebase-design skill when deciding where a seam belongs or what its interface should expose.
4. **Record planned tests.** For each settled, uncovered scenario with an approved seam, add a discoverable test named for its observable outcome, using the project’s preferred testing framework to mark it skipped or pending. Leave setup and assertions for its red step. Existing tests represent scenarios they already cover. If the framework has no skip or pending mechanism, keep a checklist of uncovered scenarios as comments.

### Loop

1. **Consider refactoring.** Any of these questions can guide a refactor. Emphasize the one that fits the moment.

   - **Before the first test**, what could I tidy to make this feature easier to implement?
   - **After each green**, ask “What would make this right?” Look for duplication in production logic, test setup, or assertions. Would removing it make the behavior easier to understand or change?
   - **Between tests**, what could I simplify to make the next test easier to write? Could its promised outcome break while the retained tests still pass? If so, keep the scenario on the list. Otherwise, verify the existing coverage and remove the redundant entry from the test list.
   - **After the last test**, what could I improve now to make this feature easier to reuse, extend, or test?

   If a refactor earns its cost, establish a passing baseline for the affected behavior. If existing coverage is insufficient, add a characterization test, verify green, and commit it before refactoring. Make one refactoring change, rerun the checks that establish green, and commit the verified refactor separately before another refactor, the next test, or completion. If no refactor earns its cost, move on. Finish here when every open scenario question is resolved, every in-scope scenario has passing coverage and no planned skips or open checklist items remain for this slice.
2. **Observe red.** Activate the next planned test by removing its skip marker and writing its setup and assertions. With a fallback checklist, select the next entry and add or strengthen one test. Run the test and observe the intended assertion fail. Resolve setup or runner failures first. Once the intended assertion fails, stage the failing test and any scaffold needed to run it. Leave unrelated changes untouched. This keeps the red checkpoint visible in the staged diff while the green implementation takes shape in the working tree. Proceed to step 3. If the test passes immediately, verify that it exercises the intended path and asserts the promised outcome. If that behavior already exists, credit equivalent coverage or retain the test if it adds meaningful characterization. In that case, verify green and proceed to step 4.
3. **Reach green.** Make it work first. Take the quickest path to green with the smallest change that satisfies the test. Leave cleanup for the following refactoring step. Run the full suite and applicable project checks. Confirm the intended cases executed and passed.
4. **Commit green.** Commit the staged test and its implementation together. For an already-covered scenario, commit any retained characterization test or test-list update. Return to step 1 once all changes for this cycle are committed.

### Rules of the loop

- **Red before green.** Write the failing test before implementing new behavior. Don't anticipate future tests or add speculative features.
- **One observable behavior per cycle.** Exercise it through the module's interface and make the smallest implementation change that satisfies the test.
- **Commit scope.** Include the remaining test list in the first verified green commit so the plan survives between cycles. Preserve unrelated staged and unstaged work. If the commit cannot be isolated safely, leave the verified changes intact and pause.

## What a good test is

**Test is decoupled from implementation**:
A good test verify behavior through public interfaces, and it survives refactors because it doesn't care about internal structure of the system.

**Test is independent**:
A good test doesn't rely on other tests, and it doesn't leave behind state that affects other tests.

**Test is fast**:
A good test runs quickly enough to be run frequently, ideally in milliseconds.

**Test is deterministic**:
A good test passes or fails consistently given the same code and environment.

**Test is clear and concise**:
A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`#expect(add(a, b) == a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all the fully functional tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.
