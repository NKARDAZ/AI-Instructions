---
description: 'Rust testing and verification guidelines: unit, integration, and doc tests, edge cases, property/regression tests, isolation, and feature verification.'
applyTo: '**/*.rs, **/tests/**'
---

# Rust Testing and Verification

## 1. Test Levels and Types

- **Unit tests (`#[cfg(test)]`):** Place unit tests alongside the logic they
  verify to test functions, structs, methods, and internal invariants in
  isolation.
- **Integration tests (`tests/`):** Verify interactions across modules, crates,
  and public interfaces through the crate's external contract in the `tests/`
  directory.
- **Doc tests (`# Examples`):** Keep examples in public API `rustdoc` comments
  compilable and up to date; avoid unnecessary `.unwrap()` in examples when
  handling via `?` or an explicit check is clearer.
- **Specialized checks:** Use property-based tests (`proptest` / `quickcheck`)
  for invariants across broad input spaces, snapshot tests for complex
  structured output or diagnostics, and regression tests to lock in every fixed
  bug so it does not recur.

## 2. Coverage Completeness and Edge Cases

- **Public behavior and error branches:** Test observable public API behavior
  and contracts first, including expected error returns and boundary or invalid
  inputs.
- **Edge values:** Always test empty collections, zero and boundary values,
  buffer and index limits, state transitions, and cancellation or error paths
  where applicable.

## 3. Isolation, Reproducibility, and Feature Flags

- **Isolation and determinism:** Keep tests independent of one another, do not
  rely on test execution order, leave no side effects in external state or the
  filesystem, and avoid flaky checks tied to randomness or real wall-clock time
  without control.
- **Feature-flag combinations:** Test builds and test suites across Cargo
  feature combinations (including `--no-default-features` and `--all-features`
  or targeted feature sets) to avoid breaking conditional compilation.
- **Proportionate verification runs:** During local iterative edits, run
  focused, fast checks (`cargo test` with a filter, `cargo clippy`,
  `cargo fmt --check`), and run full test and build matrices at PR or release
  stages or when changing shared contracts and features.
