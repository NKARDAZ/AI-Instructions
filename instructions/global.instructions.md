---
description: 'Project-agnostic baseline rules for engineering context, modularity, code quality, safe changes, and version control.'
applyTo: '**'
---

# Global Engineering Guidelines

## 1. Code Language and Output Completeness

- **Technical artifacts in English:** Write all source code comments,
  docstrings/doc comments, identifiers, error messages, log texts, and technical
  documentation in English unless a project explicitly mandates another
  language.
- **Complete output:** When generating or modifying files or code blocks, always
  provide the complete file or target code block without omissions or
  placeholders such as `// ... rest of code`.

## 2. Project Context and Documentation Alignment

- **Intent over dogma:** Treat existing project documentation and specifications
  as foundational context for architecture and design intent, not as an
  immutable dogma when code or requirements have moved ahead.
- **Do not regress working code:** Never silently revert or alter working or
  newly introduced code solely to match stale documentation.
- **Explicit discrepancy handling:** When a contradiction exists between code,
  tests, configuration, and documentation, point it out explicitly and let the
  user choose whether to update the documentation or adjust the code.

## 3. Architecture and Modularity

- **Cohesive modular design:** Structure systems into clean, logically
  self-contained components (modules, packages, crates, services) with clear
  responsibilities and acyclic dependencies.
- **Avoid artificial fragmentation:** Do not split logic into separate files,
  modules, or packages without functional cohesion or real architectural
  benefit.
- **Respect project conventions:** Follow established naming conventions,
  directory layouts, error-handling patterns, and public API boundaries in the
  repository.

## 4. Engineering Quality and Efficiency

- **Justified optimization:** Optimize performance and memory usage where
  genuinely beneficial, without sacrificing correctness, readability, security,
  or maintainability.
- **No stubs or unapproved workarounds:** Do not leave placeholder stubs
  (`TODO`, unimplemented traps, no-op handlers), unmotivated lint/compiler
  suppressions, or ad-hoc workarounds without explicit agreement.

## 5. Change Scope and Version Control

- **Minimal scoped edits:** Keep changes focused on the requested task; avoid
  opportunistic refactoring or reformatting unrelated code and files.
- **Transparent assumptions:** State key assumptions clearly when requirements
  are under-specified or multiple architectural interpretations exist.
- **Git safety:** Never run `git commit` or `git push` unless explicitly
  instructed by the user.
