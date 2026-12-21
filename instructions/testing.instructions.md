---
description: 'Testing rules: derive assertions from task requirements rather than implementation internals, avoid circular tests, and keep test suites isolated and complete.'
applyTo: '**/*test*, **/*spec*, **/tests/**'
---

# Testing Instructions

## 1. Constructing Assertions

- **Requirement-driven expectations:** Derive test expectations from task
  requirements, specifications, input/output contracts, and boundary conditions
  rather than the current structure of the function.
- **No mirror tests:** Do not duplicate internal algorithms, intermediate steps,
  or implementation branches inside a test.
- **Independent baselines:** Verify outputs against reference vectors, formal
  rules, invariants, or a separate simplified check rather than constants
  derived from the code under test.
- **Public API boundaries:** Test behavior through public interfaces; access
  private structures only for isolated verification of complex internal
  algorithms.

## 2. Failure Handling and Regressions

- **No test fitting:** When a test fails, determine first whether the defect is
  in the implementation or in the test expectation. Do not weaken assertions
  (for example, replacing exact checks with `is_ok()` or empty stubs) just to
  pass a run.
- **Regression checks:** After fixing a bug, add a test reproducing the original
  failure scenario from the task specification, not only the new error message
  or log.

## 3. Scenarios, Isolation, and Output

- **Negative and boundary inputs:** Include empty and extreme values, malformed
  inputs, I/O errors, timeouts, and cancellations.
- **Isolation:** Do not tie tests to execution order, network access,
  uncontrolled system clock readings, or leftover disk artifacts.
- **Explicit preconditions:** Declare external dependencies, assumptions, and
  test fixtures explicitly in the test code.
