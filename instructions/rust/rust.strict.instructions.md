---
description: 'Strict Rust prohibitions and safety rules: no unsafe, panic prevention, memory discipline, and code hygiene.'
applyTo: '**/*.rs'
---

# Strict Rust Prohibitions and Constraints

## 1. Memory and Thread Safety

- **No `unsafe`:** Using `unsafe` is strictly forbidden across the entire
  codebase.
- **No global mutable state:** Avoid `static mut` and unsafe singletons — pass
  context explicitly or use thread-safe primitives (`OnceLock` / `LazyLock`)
  when global access is justified.

## 2. Runtime Safety and Error Handling

- **No panics in production code:** Direct `.unwrap()` and `.expect()` calls are
  forbidden in library and production code — return `Result` / `Option` or rely
  on type-system guarantees (permitted only in tests or where a strict invariant
  is documented with an explicit `// INVARIANT: ...` comment).
- **Safe indexing:** Avoid unchecked slice and array indexing (`slice[i]`) in
  hot or non-trivial paths — use `.get()`, iterators, or pattern matching.
- **No silent error suppression:** Do not ignore errors via `let _ = ...` or
  empty `Err(_) => {}` arms without an explicit comment explaining why ignoring
  the error is safe.
- **No overly broad error types:** Avoid vague, uninformative error types (such
  as `Box<dyn Error>` or plain strings) in public and internal core layers.

## 3. Memory and Async Constraints

- **No uncontrolled cloning:** Avoid `.clone()` in hot paths and loops, and do
  not use `.clone()` to bypass the borrow checker without justification.
- **No hidden allocations in critical loops:** Do not use `format!` or
  repeatedly allocate `Vec`, `String`, or `Box` on every iteration where a
  buffer can be reused.
- **Stack and enum size discipline:** Do not bloat the stack or the size of all
  `enum` variants with large structs without boxing (`Box` or `Arc`).
- **No blocking calls in async/latency-critical paths:** Do not perform blocking
  I/O or heavy synchronous operations inside latency-sensitive or async sections
  where they can block a thread.

## 4. Codebase Hygiene

- **No unmotivated warning suppression:** Do not suppress compiler or Clippy
  warnings (`#[allow(...)]`) without an explicit comment stating the reason.
- **No debug output in production code:** Do not leave `println!`, `eprintln!`,
  or `dbg!` in production code — use structured logging or return diagnostics
  via types.
- **No dead code or clutter:** Do not leave dead code, unused dependencies, or
  commented-out logic blocks that bloat the codebase and build times (except
  placeholders or dependencies explicitly awaiting imminent use).
