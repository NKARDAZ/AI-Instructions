---
description: 'Universal code style guidelines: control flow, naming, modularity, state hygiene, comments, and scoped diffs.'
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
- **Limit nesting depth:** When three or more levels of nested conditionals or
  loops appear, simplify control flow using guard clauses, condition inversion,
  or extracting a cohesive step.
- **Explicit branching:** Prefer simple conditionals or pattern matching over
  nested ternary expressions and short-circuit chains (`&&` / `||`) whenever the
  intent is not immediately clear.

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
- **No artificial fragmentation:** Do not extract a couple of lines into a
  separate wrapper unless it is reused or hides genuinely complex logic.
- **Readable chains:** Break long expressions and transformation pipelines into
  named intermediate steps when an intermediate result is non-trivial.

## 4. State and Side Effects

- **Immutability by default:** Do not make variables or parameters mutable
  unless necessary; narrow the scope of mutable state.
- **Transparent side effects:** Do not hide input mutation, network/file I/O, or
  global state changes behind names like `get_*`, `is_*`, or `format_*`.
- **Justified reuse:** Extract duplicated logic when it shares a single reason
  to change, but do not merge two fragments that merely look similar by
  coincidence.

## 5. Comments, Diffs, and Complete Output

- **Explain why, not what:** Use comments to explain intent, invariants, API
  constraints, and workarounds—not to restate obvious code.
- **Scoped diffs:** During targeted edits, apply style rules to new and modified
  code without reformatting neighboring unrelated sections of the file.
- **Complete output:** When generating or modifying files and code blocks,
  always output the full snippet without omissions such as
  `// ... rest of code`.
