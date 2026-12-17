---
description: 'Strict Rust prohibitions and safety rules: no unsafe, concurrency and async cancellation safety, panic prevention, memory discipline, and code hygiene.'
applyTo: '**/*.rs'
---

# Strict Rust Prohibitions and Constraints

## 1. Memory, Thread, and Lifecycle Safety

- **No `unsafe`:** Using `unsafe` is strictly forbidden across the entire
  codebase; specific cases where `unsafe` may be necessary may be worked out
  separately as an exception only when applying `safe` logic is impossible —
  otherwise code must always remain `safe`. When applying an exception, follow
  these requirements:
  - explicitly and clearly justify the `unsafe` logic: why it is needed, why a
    `safe` implementation is impossible or unviable in that case, what
    invariants must hold, and why the chosen implementation is sound;
  - scope `unsafe` to the smallest possible block or function and isolate it
    behind a safe wrapper with a safe contract without leaking `unsafe`
    preconditions into the public API;
  - document the invariants and why they hold directly in the code via a
    `// SAFETY: ...` comment (review notes or external docs do not replace an
    in-code comment);
  - cover the behavior with tests (including edge cases and invariants) and run
    `cargo miri test` where applicable;
  - record the exception during review (and document recurring patterns in
    project decision records/ADR where appropriate).
- **No global mutable state:** Avoid `static mut` and unsafe singletons — pass
  context explicitly or use thread-safe primitives (`OnceLock` / `LazyLock`)
  when global access is justified.
- **Synchronization and lifecycle safety:** Prevent deadlocks, lock-ordering
  violations, unsafe reentrancy during state mutations, and access to resources
  or contexts after they are closed or invalidated.
- **Complete output when modifying code:** When generating or modifying files
  and code blocks, always provide the complete file or target snippet without
  omissions such as `// ... rest of code`.

## 2. Runtime, Async, and Error Handling Safety

- **No panics in production code:** Direct `.unwrap()` and `.expect()` calls are
  forbidden in library and production code — return `Result` / `Option` or rely
  on type-system guarantees (permitted only in tests or where a strict invariant
  is documented with an explicit `// INVARIANT: ...` comment).
- **Safe indexing:** Avoid unchecked slice and array indexing (`slice[i]`) in
  hot or non-trivial paths — use `.get()`, iterators, or pattern matching.
- **No silent error suppression or ignored lock poisoning:** Do not ignore
  errors via `let _ = ...` or empty `Err(_) => {}` arms (including `PoisonError`
  on `Mutex`/`RwLock`) without an explicit comment explaining why ignoring the
  error is safe.
- **No overly broad error types:** Avoid vague, uninformative error types (such
  as `Box<dyn Error>` or plain strings) in public and internal core layers.
- **Async cancellation safety:** Do not leave half-updated state, broken
  invariants, or held resources in `async` code when a future is dropped or
  cancelled (e.g., via `select!` or timeouts) — design steps to be
  cancellation-safe or commit state atomically.
- **No blocking calls in async or latency-critical paths:** Do not perform
  blocking I/O or heavy synchronous operations inside async or latency-sensitive
  sections where they can block a thread.

## 3. Memory and Hidden Cost Constraints

- **No uncontrolled cloning:** Avoid `.clone()` in hot paths and loops, and do
  not use `.clone()` to bypass the borrow checker without justification.
- **No hidden allocations in critical loops:** Do not use `format!` or
  repeatedly allocate `Vec`, `String`, or `Box` on every iteration where a
  buffer can be reused.
- **Stack and enum size discipline:** Do not bloat the stack or the size of all
  `enum` variants with large structs without boxing (`Box` or `Arc`).

## 4. Codebase and Build Hygiene

- **No unmotivated warning suppression:** Do not suppress compiler or Clippy
  warnings (`#[allow(...)]`) without an explicit comment stating the reason.
- **No debug output in production code:** Do not leave `println!`, `eprintln!`,
  or `dbg!` in production code — use structured logging or return diagnostics
  via types.
- **No dead code or clutter:** Do not leave dead code, unused dependencies, or
  commented-out logic blocks that bloat the codebase and build times (except
  placeholders or dependencies explicitly awaiting imminent use).
