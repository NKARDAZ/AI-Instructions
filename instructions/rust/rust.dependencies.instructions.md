---
description: 'Rust guidelines for evaluating, proposing, isolating, and managing external crates: pragmatic ecosystem use, compatibility, architecture fit, Cargo features, and dependency discipline.'
applyTo: '**/*.rs, **/Cargo.toml'
---

# Working with External Crates in Rust

## 1. When to Propose and Use External Crates

- **Rely on the ecosystem for non-trivial problems:** Do not restrict solutions
  artificially to the standard library (`std`) when a proven crate noticeably
  simplifies implementation, improves reliability, or covers subtle edge cases
  that are easy to miss in hand-rolled code.
- **Promising yet proven solutions:** Alongside established ecosystem staples,
  proactively surface and suggest modern or less obvious crates and tools that
  have already proven themselves in practice, are actively maintained, and offer
  clear advantages for the problem. Unfamiliarity in the current project context
  does not equal immaturity — propose such options when they are genuinely sound
  and fitting.
- **Account for the project idea and feature set as a whole:** Look beyond a
  narrow local bottleneck — evaluate how a crate or technology fits the
  project's broader vision, data model, usage scenarios, and planned features
  rather than just a single line or function.
- **Propose stronger alternatives:** If a technology already chosen or planned
  for the project fits the core idea and requirements less well than a stronger
  ecosystem alternative, propose that alternative directly and explain why it is
  a better match for the scenario.
- **Common areas where crates are justified (examples, not a checklist):**
  - format parsing, grammars, and serialization (`serde`, `toml`, `ron`,
    `winnow`, `nom`);
  - data storage, querying, and embedded or distributed engines;
  - dates, times, and time zones (`jiff`, `time`, `chrono`);
  - Unicode, normalization, localization, and text processing (`icu`,
    `unicode-segmentation`, `fluent`);
  - CLI, configuration, and diagnostics (`clap`, `tracing`, `thiserror`,
    `anyhow` at the application layer);
  - concurrency, asynchrony, and parallelism (`tokio`, `rayon`, `crossbeam`);
  - paths, globs, regular expressions, and filesystem traversal (`camino`,
    `ignore`, `regex`, `walkdir`).
- **Cases where a crate is unnecessary:** Do not propose an external dependency
  when the task comes down to a short, transparent `std` function, has no subtle
  edge cases, and carries no safety or specification-compliance risk.
- **Justify every proposal:** When proposing a new crate or an alternative
  technology, explicitly state:
  1. which task, module, feature, or architectural layer it addresses in light
     of the project's intent;
  2. which implementation details, constraints, or failure modes it lifts from
     local code;
  3. what alternatives exist (including a `std` solution, already-selected
     technologies, or existing workspace/crate dependencies) and why the
     proposed option is preferable;
  4. which trade-offs or constraints require attention (binary/build size,
     feature flags, `no_std`, `unsafe`, license, or migration effort when
     replacing an existing choice).

## 2. Proportion, Compatibility, and Avoiding Unnecessary Dependencies

- **Check existing dependencies first:** Before proposing a new crate, check
  whether `Cargo.toml` or `[workspace.dependencies]` already includes a crate
  that covers the need (directly or by enabling the right feature flag).
- **Environment and project policy constraints:** Evaluate each candidate
  against codebase requirements:
  - `no_std` / `alloc` support when the project or crate does not rely on `std`;
  - absence of `unsafe` on public or target paths (and alignment with project
    safety policies);
  - MSRV and target platform compatibility (`target`-specific dependencies);
  - license compatibility with the project and acceptable transitive dependency
    weight (compile times, binary size).
- **Signals of crate quality:** Favor crates with established adoption, clear
  documentation, active maintenance, and predictable APIs; avoid abandoned,
  unvetted, or redundant libraries without strong justification.
- **Avoid bloated dependencies:** Do not pull in a heavy framework or
  multi-purpose crate for a single minor capability — restrict feature sets to
  what is needed (`default-features = false` where warranted).
- **Care with `Cargo.toml`:** Do not edit `Cargo.toml` or `Cargo.lock` on your
  own when the request asks only for analysis, recommendations, design, or
  source code edits.

## 3. Architectural Isolation and Dependency Boundaries

- **Protect public APIs from type leakage:** Do not leak external crate types
  into the public API of core or domain crates without clear justification; wrap
  them in domain types or gate integration behind an optional feature flag so
  swapping a dependency does not break downstream callers.
- **Layer separation:** Keep heavy infrastructure crates (I/O, networking, CLI,
  serialization, logging, storage engines) in appropriate adapter or application
  crates rather than polluting a pure domain core.
- **Intentional use of `anyhow` and `thiserror`:** In library and domain code,
  rely on typed errors (`thiserror` or manual `Error` implementations) rather
  than untyped wrappers (`anyhow`), which belong at top-level application
  boundaries such as CLIs and binaries.

## 4. Dependency Organization in `Cargo.toml` and Workspaces

- **Centralize in workspaces:** In a multi-crate workspace, declare shared
  versions and baseline settings in `[workspace.dependencies]` and reference
  them in member crates via `{ workspace = true }`, adding crate-specific
  feature flags locally where needed.
- **Design feature flags deliberately:** Mark dependencies as `optional = true`
  when they are only needed for specific scenarios or modules. Name and group
  features around meaningful capabilities, avoid mutually exclusive
  combinations, and prevent core functionality from implicitly depending on an
  optional crate.
- **Account for additive feature propagation:** Keep feature flags additive so
  combining features across a workspace does not break existing APIs or alter
  behavior incompatibly.
- **Keep manifest sections clean:** Separate `[dependencies]`,
  `[dev-dependencies]` (tests, benchmarks), and `[build-dependencies]`
  (`build.rs`) instead of mixing test or build tooling into production
  dependencies, and scope platform-specific crates under
  `[target.'cfg(...)'.dependencies]`.
- **Hygiene without losing planned work:** Do not leave forgotten or unused
  dependencies behind; if a dependency is intentionally staged for an upcoming
  milestone, that intent should be clear from project context.
