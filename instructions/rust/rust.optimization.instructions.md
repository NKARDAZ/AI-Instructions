---
description: 'Justified Rust performance and memory optimization guidelines.'
applyTo: '**/*.rs'
---

# Justified Rust Optimization

Apply optimizations only where genuinely warranted, where they improve
performance or reduce memory usage, and where they do not degrade correctness,
readability, safety, or maintainability:

## 1. Strings, Slices, and Ownership

- **Bytes over strings:** Use byte representations (`&[u8]`, `Vec<u8>`) where
  text/Unicode semantics are unnecessary and byte-level handling suffices.
- **Borrowing over ownership:** Pass `&` and `&mut` references instead of
  transferring ownership when the callee only needs to read or make targeted
  mutations.
- **Slices in function signatures:** Accept `&[T]`, `&[u8]`, or `&str` in
  function parameters instead of `&Vec<T>` or `&String` to avoid extra copies
  across callers with different sources.
- **Clone control and `Cow`:** Hoist cloning out of loops or use `Cow<'_, str>`
  / `Cow<'_, [T]>` when reads without mutation predominate.
- **Value moves and lazy initialization:** Use `OnceLock` / `LazyLock` or
  deferred initialization for heavy resources; use `mem::take` and
  `mem::replace` to move values without unnecessary cloning.

## 2. Memory, Buffers, and Allocations

- **Buffer reuse:** Clear and reuse `Vec`, `String`, and buffers across loop
  iterations (`clear()`), and preallocate with `with_capacity` when size is
  known in advance.
- **Stack buffers:** Use stack buffers or heap-fallback structures (such as
  `SmallVec` / `ArrayVec` or local arrays) for small sizes when backed by
  measurements.
- **Streaming and allocation economy:** Process large payloads in streams or
  chunks, release buffers promptly, write into an existing buffer (`write!`)
  instead of extra `format!` calls, and use `sort_unstable` and byte search
  (`memchr`) where appropriate.
- **Fewer intermediate conversions:** Avoid intermediate
  serialization/deserialization and redundant format conversions between
  pipeline stages.

## 3. Data Structures and Memory Layout

- **Data structure selection and layout:** Use `Vec` instead of `LinkedList`,
  `VecDeque` for queues, and `Box<str>` or `Box<[T]>` for immutable fixed-size
  data; account for struct field alignment and ordering.
- **Compact types and representations:** Use compact numeric types (`u8`, `u16`,
  `u32`), explicit representations, and bitflags where value ranges are known to
  be bounded.
- **Enum size and cache locality:** Move large `enum` variant payloads into
  `Box` or separate structs, and account for cache locality and branch
  predictability in tight loops.
- **Hash tables and lookup tables:** Use the Entry API instead of double
  lookups, choose an appropriate hasher for non-cryptographic workloads (when
  hash-DoS is not a risk), and use lookup tables (`[T; N]`, `phf`) for bounded
  sets or alphabets.

## 4. Execution, Concurrency, and Measurements

- **Iterators and lazy evaluation:** Build iterator chains (and parallel
  processing where appropriate) without unnecessary `.collect()` calls when the
  full collection is not needed.
- **Static dispatch:** Prefer generics and static dispatch over `Box<dyn Trait>`
  in speed-critical paths when the concrete type is known at compile time.
- **Lock minimization:** Narrow `Mutex` / `RwLock` guard lifetimes, and use
  atomics (`Atomic*`) or local buffers merged afterward instead of frequent
  locks inside loops.
- **Measurement-driven tuning:** Base optimizations on profiling and benchmarks
  (such as `criterion`, `DHAT`, `flamegraph`) rather than guesswork.
