---
description: 'Universal code style guidelines: control flow, naming, modularity, state hygiene, data contracts, comments, and scoped diffs.'
applyTo: '**/*.rs, **/*.ts, **/*.tsx, **/*.js, **/*.jsx, **/*.py, **/*.cs, **/*.vue, **/*.go, **/*.java, **/*.kt'
---

# Universal Code Style Guidelines

## 1. Control Flow and Nesting

- **Early returns (guard clauses):** Check error, empty, and boundary cases at
  the start of a function and exit immediately (`return`, `continue`, `break`,
  throw), keeping the main path at the lowest possible nesting level.
- **No unnecessary `else`:** Do not write `else` after a branch that
  unconditionally exits (`return`, `break`, `continue`, throw/raise)—the
  following block executes only when the condition is false, resulting in
  flatter, more readable code with identical behavior.
- **Data-driven dispatch over branching:** Replace repetitive `if / else if`
  or `switch` chains keyed by tags, types, or commands with lookup tables,
  dispatch maps, or rule registries when it improves extensibility.
- **Limit nesting depth:** When three or more levels of nested conditionals or
  loops appear, simplify control flow using guard clauses, condition inversion,
  or extracting a cohesive step.
- **Explicit branching and no mode flags:** Prefer simple conditionals or
  pattern matching over nested ternary expressions and short-circuit chains
  (`&&` / `||`) whenever the intent is not immediately clear. Avoid boolean
  mode parameters that mask two distinct algorithms in one function.

## 2. Naming and Constants

- **Role-based naming:** Name variables, functions, and types after their role
  in the task, avoiding generic names (`data`, `info`, `tmp`, `flag`, `res`)
  outside tiny local scopes.
- **Boolean names as assertions:** Phrase boolean variables and predicates as
  clear assertions (`is_ready`, `has_permission`, `should_retry`) and avoid
  double negation.
- **No magic values:** Extract non-obvious numbers, limits, timeouts, and string
  literals into named constants with clear purpose and units.

## 3. Function Size and Cohesion

- **One function, one responsibility:** Keep functions focused on a single clear
  step; do not mix parsing, domain logic, I/O, and response formatting in one
  body.
- **Deep modules over thin wrappers:** Hide implementation complexity behind a
  minimal interface; avoid micro-functions that merely forward arguments and
  scatter context.
- **No artificial fragmentation:** Do not extract a couple of lines into a
  separate wrapper unless it is reused or hides genuinely complex logic.
- **Single organizing axis per level:** Do not mix orthogonal dimensions
  (layers, features, entity types) at the same directory/module level; compose
  them hierarchically.
- **Readable chains:** Break long expressions and transformation pipelines into
  named intermediate steps when an intermediate result is non-trivial.

## 4. State, Contracts, and Side Effects

- **Immutability by default:** Do not make variables or parameters mutable
  unless necessary; narrow the scope of mutable state and avoid global
  dependencies.
- **Parse, don’t validate:** At system boundaries, parse raw inputs into a
  type-safe or invariant-checked representation instead of re-validating
  half-valid objects inside the core.
- **Make illegal states unrepresentable:** Encode invariants and mutually
  exclusive rules in data models and types rather than conventions or comments.
- **I/O boundaries and transparent side effects:** Isolate pure logic from
  network, disk, clocks, and global state; do not hide input mutation or side
  effects behind names like `get_*`, `is_*`, or `format_*`.
- **Justified reuse:** Extract duplicated logic when it shares a single reason
  to change (a single source of truth for rules), but do not merge two
  fragments that merely look similar by coincidence.

## 5. Comments, Diffs, CI, and Complete Output

- **Explain why, not what:** Use comments to explain intent, invariants, API
  constraints, workarounds, and trade-offs—not to restate obvious code.
- **Automate checks:** Enforce formatting, linting, and tests in automated
  pipelines/CI so reviews focus on logic and contracts rather than mechanical
  style.
- **Scoped diffs:** During targeted edits, apply style rules to new and modified
  code without reformatting neighboring unrelated sections of the file.
