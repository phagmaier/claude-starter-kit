---
name: tdd
description: Implement or fix behavior test-first (write a failing test, make it pass, then refactor) with tests that are worth keeping. Use for logic and behavior changes, bug fixes that need regression protection, or when test-first development is requested.
user-invocable: false
license: Complete terms in LICENSE
---

# Test-Driven Development

Build behavior in small red-green-refactor cycles. Writing the test first, from the requirement, keeps the expected result independent of the implementation, so the test can catch a wrong implementation instead of mirroring it.

## Before writing tests

Read the requirement and the existing tests. Pick the cheapest test level that genuinely exercises the behavior (unit, integration, or browser), and extend existing tests and setup where they fit. Use this for behavior that matters; cosmetic changes, docs, and trivial wiring need no new tests.

## The cycle

1. **Red:** write a focused test for the next behavior, with the expected result taken from the requirement or a worked example. Run it and confirm it fails because the behavior is missing, not because of setup or syntax errors.
2. **Green:** write enough code to pass it. Run it with the neighboring tests.
3. **Refactor:** clean up while the tests stay green.
4. Repeat for the next behavior or failure case. Don't write a large speculative suite up front.

For a bug fix, the test must fail against the bug and pass with the fix.

## Tests worth keeping

Each test protects a distinct behavior or a realistic regression, and would fail if that behavior broke. Assert observable results, not internal call sequences, so tests survive refactoring. Don't compute expected values with the code under test, don't test that a mock returns what it was told to, and don't add cases that cover the same behavior again. Keep fixtures and helpers small.

See [tests.md](tests.md) for examples of independent expectations and contract-level tests, and [mocking.md](mocking.md) for when to use test doubles.
