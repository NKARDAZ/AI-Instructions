---
description: 'Rust xtask guidelines: using a workspace binary crate via cargo xtask instead of external task runners or scripts, and enforcing a clean modular layout.'
applyTo: '**/xtask/**/*.rs, **/Cargo.toml'
---

# Project Task Automation via `xtask` in Rust

## 1. Core Approach and Motivation for Using `xtask`

- **The `xtask` pattern:** Auxiliary project tasks (building, code generation,
  fetching external data needed for builds, dev modes, artifact publishing,
  Git operations, checks, and running workflows) are structured as a separate
  binary crate inside the `workspace` and invoked uniformly via
  `cargo xtask <command>`.
- **Prefer `xtask` over external runners and scripts:** When a task can be
  solved cleanly, reliably, and portably in Rust inside `xtask`, prefer this
  approach over external task runners (such as `Makefile`, `just`, or `task`),
  heavy shell scripts, or standalone utilities for routine workflows (such as
  pushing a built web app `dist` to a third-party Git repository).
- **Single language and project context:** Writing tasks in Rust lets you reuse
  shared types, constants, configurations, and functions from `workspace`
  crates, stay cross-platform without duplicating logic across shells (`bash`,
  `cmd`, PowerShell), and avoid sprawling external tools and scripts.
- **Scope boundaries:** Do not pull everything into `xtask` for its own sake: if
  an operation is trivial and does not require `xtask`-level logic, data
  handling, or portability, do not overcomplicate the setup with extra wrappers;
  where a task hits complex system or external specifics, weigh whether `xtask`
  logic or a targeted external tool is more reliable.

## 2. Base Module Hierarchy in `xtask`

When organizing an `xtask` crate, follow this baseline `src/` layout:

- `src/cmd/` — thin command wrappers and CLI argument parsing connecting user
  input to concrete workflows.
- `src/build/` — modular build, packaging, and artifact preparation pipelines
  (including fetching external build inputs or handling multiple targets/apps
  in a monorepo).
- `src/dev/` — local development workflows and modes, hot reload, emulation,
  and fast feedback loops.
- `src/git/` — shared, reusable helpers and primitives for repository and
  version-history operations consumed by other modules.
- `src/tasks/` — standalone end-to-end operations and automation workflows
  (deployment, artifact publishing, release and maintenance routines composing
  logic from `build/`, `git/`, `shared/`, and `utils/`).
- `src/utils/` — shared low-level utilities (filesystem operations, processes,
  formatting, small helpers).
- `src/shared/` — shared reusable domain/infrastructure logic components,
  models, and contracts used across different branches of `xtask`.

Adding new modules or submodules is allowed when justified by growing complexity
and aligned with cohesion and avoiding artificial fragmentation.

## 3. Architecture, Safety, and Maintenance of `xtask`

- **Thin command layer:** Keep `src/cmd/` thin — flag parsing and routing should
  call functions in `tasks/`, `build/`, `dev/`, and `shared/` rather than
  embedding heavy business or build logic.
- **Clear separation of responsibilities:** Do not mix CLI details, build
  pipelines, Git operations, and shared helpers in one module; extract
  reusable behavior into `shared/`, `utils/`, or `git/` according to purpose.
- **Transparency in external commands and network/filesystem I/O:** Log steps
  and external commands clearly, check exit codes, propagate errors with
  meaningful context, and avoid hidden destructive actions (overwrites, force
  pushes, or deletions) without explicit intent and safeguards.
- **Alignment with Rust codebase rules:** Apply the project's general quality,
  safety, and style rules to `xtask` code (including forbidden unsafe constructs
  where disallowed in the codebase, careful handling of paths, processes, and
  errors, and complete code output).
