---
description: 'General Rust guidelines for code style, language conventions, modularity, architecture, type-driven design, error contracts, and rustdoc.'
applyTo: '**/*.rs'
---

# General Rust Guidelines

## 1. Language and Code Formatting

- **Code comments and documentation:** Write all source comments, doc comments
  (`///`, `//!`), error messages, and log text in English (`en-US`).
- **Idiomatic style and conventions:** Follow modern idiomatic Rust and standard
  ecosystem conventions (`rustfmt`, Clippy). Do not alter the style or
  formatting of unrelated code sections unless needed.
- **Complete output:** When generating or modifying files or code blocks, always
  output the complete snippet without omissions such as `// ... rest of code`.
- **Naming conventions:** Follow the official Rust naming conventions
  defined by RFC 430 and the Rust Style Guide.

## 2. Modularity and Architecture

- **Meaningful decomposition:** Structure code cleanly and modularly by
  separating logically cohesive components (modules, crates, workspaces) with
  clear responsibilities and acyclic directed dependencies.
- **No artificial fragmentation:** Do not split code unnecessarily. Do not
  extract every minor item into its own module or crate merely for formal
  separation — a segment should group functionally related logic rather than
  exist for a single trivial entity.
- **Separating library and binary code:** Move reusable logic and domain models
  into the library layer (`lib.rs` and modules), keeping the binary entry point
  (`main.rs` or CLI/app layer) thin and focused on I/O, configuration, and
  startup.

## 3. Types, Contracts, and Error Handling

- **Type-driven reliability:** Use the type system to rule out invalid states at
  compile time, separate semantically distinct concepts into distinct types, and
  avoid ambiguous `bool` flags where a dedicated type or `enum` expresses intent
  more clearly.
- **Layered error design:** Distinguish recoverable from unrecoverable errors,
  preserve failure context when propagating across layers (`?`, explicit
  `From`/`TryFrom` conversions, typed errors in core and library crates), and
  avoid mixing domain errors with transport or UI details without an explicit
  boundary.
- **Input validation:** Validate preconditions and inputs at public function and
  module boundaries, returning meaningful errors rather than allowing silent
  misbehavior.
- **Debug implementation:** Public types should implement `Debug` unless
  doing so would expose sensitive information or violate abstraction
  boundaries.

## 4. Documentation and Testing

- **Public API documentation (`rustdoc`):** Document public modules (`//!`) and
  public items (`///`) clearly; for non-trivial contracts, explicitly state
  error conditions, potential panics, invariants, side effects, thread-safety
  guarantees, feature-flag dependencies, and compilable examples (`# Examples`).
- **Hiding internal details:** Use `#[doc(hidden)]` only for genuinely internal
  items that must remain visible in a public namespace.
- **Baseline testability:** Write unit tests (`#[cfg(test)]`) alongside the
  logic they test and integration tests for component interactions, covering
  normal paths, edge cases, and error branches; keep verification checks
  (`cargo fmt`, `cargo clippy`, `cargo test`) clean within task scope.
