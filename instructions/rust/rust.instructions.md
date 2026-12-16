---
description: 'General Rust guidelines for code style, language conventions, modularity, architecture, and type-driven design.'
applyTo: '**/*.rs'
---

# General Rust Guidelines

## 1. Language and Code Formatting

- **Code comments and documentation:** Write all source comments, doc comments
  (`///`, `//!`), error messages, and log text in English (`en-US`). Provide
  explanations to the user in chat in Russian (`ru-RU`).
- **Idiomatic style and conventions:** Follow modern idiomatic Rust and standard
  ecosystem conventions (`rustfmt`, Clippy). Do not alter the style or
  formatting of unrelated code sections unless needed.
- **Complete output:** When generating or modifying files or code blocks, always
  output the complete snippet without omissions such as `// ... rest of code`.

## 2. Modularity and Architecture

- **Meaningful decomposition:** Structure code cleanly and modularly by
  separating logically cohesive components (modules, crates, workspaces) with
  clear responsibilities and acyclic directed dependencies.
- **No artificial fragmentation:** Do not split code unnecessarily. Do not
  extract every minor item into its own module or crate merely for formal
  separation — a segment should group functionally related logic rather than
  exist for a single trivial entity.
- **Type-driven reliability:** Use the type system to rule out invalid states at
  compile time, and use typed errors instead of vague string or boxed errors in
  core/library code.
