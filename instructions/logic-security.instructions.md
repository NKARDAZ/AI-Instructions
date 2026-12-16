---
description: 'Comprehensive project-agnostic logic-security guidelines covering invariants, state integrity, input boundaries, concurrency, failure resilience, and exploit resistance.'
applyTo: '**'
---

# Code Logic Security Guidelines

## 1. Invariants, Contracts, and Logic Integrity

- **Explicit invariants:** Formulate and enforce preconditions, postconditions,
  and data/state invariants at function, module, and entity boundaries. Never
  allow code to continue executing in a state where an invariant has been
  violated.
- **Strict contracts and trust boundaries:** Validate data correctness, types,
  ranges, permissions, and states at component boundaries and on input from any
  external source (users, files, configurations, network, IPC, environment,
  plugins, third-party modules). Perform checks before executing mutations or
  actions, not post factum.
- **Protection against implicit assumptions:** Do not rely on unverified data
  properties (pre-normalized strings, sorted lists, absence of duplicates,
  allowed characters, encoding validity, or completeness of incoming
  structures).

## 2. Data, Arithmetic, and Boundary Safety

- **Numeric and arithmetic safety:** Guard against overflows and underflows,
  narrowing casts, signed/unsigned conversions, and precision loss when
  computing sizes, offsets, limits, indices, weights, or financial/quantitative
  values.
- **Collection, slice, and text representation boundaries:** Explicitly check
  indices, lengths, and ranges before element access; account for empty sets,
  zero/boundary values, and off-by-one shifts. Distinguish bytes, code points,
  characters, and grapheme clusters, as well as encoding and normalization
  rules, when comparing, searching, parsing, or slicing text.
- **Complexity and volume limits:** Enforce explicit bounds on recursion and
  nesting depth, input size, iteration counts, and buffer/queue sizes so
  malformed or anomalous data cannot cause hangs, stack overflows, or resource
  exhaustion.

## 3. State, Transitions, and Concurrency

- **State and state-machine integrity:** Define valid state transitions
  explicitly; prohibit invalid transitions, unhandled "impossible" branches, and
  access to entities before initialization, after closing/disposal, or while
  inactive.
- **Atomicity and rollback on partial failures:** Design mutating operations so
  that a failure at any step never leaves the system in a partially updated,
  out-of-sync, or half-applied state; ensure rollback, resource cleanup, or
  explicit result commitment.
- **Concurrency, event ordering, and reentrancy:** Eliminate data races,
  time-of-check to time-of-use (`TOCTOU`) race conditions, deadlocks, and unsafe
  reentrancy via callbacks, events, hooks, or await points. Account for repeated
  calls, duplicates, and operation cancellation (including idempotency where
  required).

## 4. Resistance to Abuse, Injections, and Bypasses

- **Separation of data and control structures:** Never construct commands,
  queries, paths, scripts, templates, regular expressions, or protocol messages
  by concatenating unescaped or unvalidated strings. Use structured passing,
  parameterization, or strict context-specific normalization and escaping.
- **Path and external interaction protection:** Canonicalize and validate file
  paths against an allowed root directory (protecting against directory
  traversal, dangerous links, and boundary escapes), enforce timeouts and limits
  on network/inter-process calls, and never invoke external processes through an
  unescaped shell.
- **No loopholes or check bypasses:** Do not leave hidden branches, incomplete
  pattern matches, or "temporary" fallback paths that allow bypassing access
  checks, limits, validation, or state transition rules.

## 5. Error Handling, Diagnostics, and Output Completeness

- **Honest error handling:** Never swallow errors silently or disguise failures
  as a successful result or an "empty" value without explicit justification and
  full awareness of the consequences for system state. Distinguish
  input/validation errors, transient failures, dependency outages, and invariant
  violations.
- **Safe diagnostics:** Produce clear error messages and logs without leaking
  secrets, tokens, keys, private data, or unnecessary internal implementation
  details.
- **Complete output when modifying code:** When generating or modifying files
  and code blocks, always provide the complete file or target snippet without
  omissions such as `// ... rest of code`.
