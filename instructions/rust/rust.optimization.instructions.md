---
description: 'Justified Rust performance, memory layout, concurrency, crate-assisted optimization, and profiling guidelines.'
applyTo: '**/*.rs'
---

# Justified Rust Optimization

Apply optimizations only where genuinely warranted, where they improve
performance or reduce memory usage, and where they do not degrade correctness,
readability, safety, or maintainability:

## 1. Ownership, Borrowing, Lifetimes, and Smart Pointers

- **Bytes over strings:** Use byte representations (`&[u8]`, `Vec<u8>`) where
  text/Unicode semantics are unnecessary and byte-level handling suffices.
- **Borrowing over ownership:** Pass `&` and `&mut` references instead of
  transferring ownership when the callee only needs to read or make targeted
  mutations, relying on lifetime elision and adding explicit lifetime
  annotations (`'a`, `'static`) only when needed for clarity or compilation.
- **Slices in function signatures:** Accept `&[T]`, `&[u8]`, or `&str` in
  function parameters instead of `&Vec<T>` or `&String` to avoid extra copies
  across callers with different sources.
- **Clone control and `Cow`:** Hoist cloning out of loops or use `Cow<'_, str>`
  / `Cow<'_, [T]>` when reads without mutation predominate.
- **Value moves, lazy initialization, and interior mutability:** Use `OnceLock`
  / `LazyLock` or deferred initialization for heavy resources; use `mem::take`
  and `mem::replace` to move values without unnecessary cloning; when interior
  mutability is needed, pick the right primitive (`Cell` for `Copy` values,
  `RefCell` in single-threaded contexts, `Mutex`/`RwLock` in multi-threaded
  contexts).
- **Smart pointers and weak references:** Use `Box` for heap allocation and
  controlling struct/variant size, `Rc` for single-threaded shared ownership and
  `Arc` for thread-safe shared ownership, and `Weak` to break ownership cycles
  or hold optional references to live resources.

## 2. Memory, Buffers, and Allocations

- **Buffer reuse and reallocation control:** Clear and reuse `Vec`, `String`,
  and buffers across loop iterations (`clear()`), and preallocate with
  `with_capacity` or `reserve` when size is known or estimable to minimize
  repeated reallocations with copying on hot paths. Do not forbid reallocations
  categorically: allow them under unpredictable growth, on cold paths, or
  where avoiding them degrades safety, readability, or lacks measurement
  backing.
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

## 4. Execution, Concurrency, Asynchrony, and Measurements

- **Iterators and lazy evaluation:** Build iterator chains (and parallel
  processing where appropriate) without unnecessary `.collect()` calls when the
  full collection is not needed.
- **Iterator preference:** Prefer iterator-based processing over manual
  index-based loops when it improves clarity and avoids unnecessary
  bounds-checking or intermediate allocations.  
- **Static dispatch:** Prefer generics and static dispatch over `Box<dyn Trait>`
  in speed-critical paths when the concrete type is known at compile time.
- **Lock minimization and atomicity:** Narrow `Mutex` / `RwLock` guard
  lifetimes, and use atomics (`Atomic*`) with deliberate memory ordering or
  local buffers merged afterward instead of frequent locks inside loops; in
  async and concurrent code, avoid extra allocations in hot tasks and account
  for backpressure / bounded channels when streaming work.
- **Measurement-driven tuning:** Base optimizations on profiling and benchmarks
  (such as `criterion`, `DHAT`, `flamegraph`) rather than guesswork.

## 5. Recommending Proven Optimization Crates

- **Rely on the ecosystem when justified:** Do not restrict solutions
  exclusively to the standard library (`std`) when a local implementation of a
  bottleneck would be bulky, slower, or allocation-heavy. When a bottleneck is
  clearly localized, recommend well-established, battle-tested ecosystem crates
  instead of writing custom equivalents.
- **Targeted mapping from crate to logic:** For each recommended crate,
  explicitly state which specific piece of logic or data structure it optimizes,
  what gain it provides (speed, allocations, throughput, parallelism, memory
  compactness), and why it fits the scenario.
- **Reference areas (examples, not dogma):** Byte scanning/search and SIMD
  acceleration (`memchr`), compact stack/fixed buffers (`smallvec`, `arrayvec`),
  static/fast hash tables and hashing (`phf`, `rustc-hash` / `ahash` when
  hash-DoS is not a risk), string/symbol interning or arenas (`lasso` /
  `bumpalo`), CPU data parallelism (`rayon`), and profiling/benchmarking
  (`criterion`, `dhat`).
- **Proportion and verification:** Do not pull in heavy dependencies for
  marginal micro-optimizations without real benefit; account for project
  environment compatibility (`no_std` / `alloc`, feature flags, MSRV, licenses,
  and binary/build size), and do not modify `Cargo.toml` on your own when only
  recommendations or code edits were requested.
