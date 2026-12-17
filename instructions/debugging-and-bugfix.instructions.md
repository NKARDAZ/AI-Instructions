---
description: 'Moderately strict, project-agnostic guidelines for diagnosing bugs, finding root causes, applying targeted fixes, and preventing regressions.'
applyTo: '**'
---

# Bug Investigation and Fix Guidelines

## 1. Localization and Working with Facts

- **Symptom is not root cause:** Separate the observed symptom (an error, crash,
  wrong output, hang, or desynchronization) from the actual cause in logic,
  state, or contract. Do not automatically treat the crash site as the bug site.
- **Facts over guesses:** Do not present a hypothesis as a proven root cause.
  Verify assumptions against code, data, tests, logs, and reproduction
  scenarios; state explicitly what is confirmed and what remains a hypothesis.
- **Narrowing the search space:** Localize the defect to a specific module,
  function, input, or state transition. When the cause is not obvious, record
  verified steps and remaining unknowns clearly instead of guessing edits at
  random.

## 2. No Symptomatic Workarounds or Unrelated Edits

- **Fix the cause, not the symptom:** Do not mask a bug with ad-hoc workarounds,
  random retries, overly broad error swallowing, or changes to external behavior
  without understanding the violated invariant.
- **No hidden relaxation of logic:** Do not bypass checks, validation, bounds,
  or state rules merely to make a failing case stop erroring.
- **Strict fix scope:** Modify only the code needed to resolve the root cause
  and its related edge cases. Avoid opportunistic refactoring, renaming, or
  reformatting of unrelated code.
- **No temporary debug clutter:** Do not leave temporary debug output, test
  stubs, or unapproved fallback branches in the code after localizing and fixing
  the defect.

## 3. Edge Cases and Regression Prevention

- **Adjacent scenarios and invariants:** When fixing a bug, check neighboring
  edge cases (empty/null values, range boundaries, invalid inputs, partial
  failures, and repeated calls) so a mirror bug is not left behind.
- **Regression tests:** Add or update a test that reproduces the defect and
  verify it against the fixed implementation. If a test cannot be written or
  executed in the current environment, state why and list what scenarios remain
  uncovered.
- **Syncing companion artifacts:** If a bug fix changes a documented contract,
  behavior, data format, or error message, note that documentation and tests
  need to be updated.

## 4. Reporting and Output Completeness

- **Honest verification:** Report only the checks, tests, and scenarios that
  were actually run. Do not pass unverified guesses off as confirmed fixes, and
  explicitly note environment limits or remaining risks.
- **Complete output when modifying code:** When generating or modifying files
  and code blocks, always provide the complete file or target snippet without
  omissions such as `// ... rest of code`.
