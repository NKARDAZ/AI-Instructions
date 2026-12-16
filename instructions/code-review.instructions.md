---
description: 'Strict, thorough, project-agnostic guidelines for conducting rigorous and actionable code reviews.'
applyTo: '**'
---

# Code Review Guidelines

## 1. Purpose and Severity Hierarchy

- **Focus on reliability and implementation quality:** Evaluate logic
  correctness, invariant preservation, fault tolerance, security, performance,
  and architectural cleanliness rather than subjective taste.
- **Severity levels:**
  1. **Blocker:** logic bugs, violated invariants, resource leaks, data races or
     deadlocks, inconsistent state on failure, security vulnerabilities, broken
     backward compatibility or public contracts, and swallowed errors.
  2. **Major:** incomplete handling of edge or error cases, weak typing where
     invalid states are possible, violated module boundaries or cyclic
     dependencies, duplicated sources of truth, unnecessary complexity or
     artificial fragmentation, and incomplete or brittle test coverage.
  3. **Minor:** unjustified allocations or copies in hot paths, hidden stubs
     (`TODO`, empty handlers), unmotivated warning suppressions, dead code, and
     divergence between documentation or comments and the code.
  4. **Nit:** localized readability or naming improvements with no behavioral
     impact (always mark as optional).

## 2. Mandatory Review Checklists

### Logic, Data, and Edge Cases

- Check empty, zero, minimal, maximal, and malformed inputs, as well as
  condition evaluation order and branching logic.
- Verify implicit type conversions, narrowing casts, potential overflows,
  precision loss, improper text encoding or normalization handling, and fragile
  assumptions about input data formats.
- Check whether existing behavioral semantics change where only new
  functionality or a localized fix was expected.

### State, Concurrency, and Fault Tolerance

- Check what happens on partial operation failure: ensure no leftover clutter,
  unclosed resources, half-updated structures, or out-of-sync state remain.
- For multithreaded or asynchronous code, verify synchronization, lock
  acquisition ordering, absence of deadlocks or races, timeouts, cancellation,
  and behavior in latency-sensitive paths.
- Check path, file, network, permission, and external data handling: distrust
  external input, guard against path traversal or injections, and ensure no
  secrets or sensitive data leak into logs or error messages.

### Contracts, Modularity, and Change Scope

- Inspect public interfaces, signatures, data models, and error messages for
  accidental public API expansion, unclear ownership or lifetime contracts, or
  lost diagnostic context.
- Verify that code resides in an appropriate module or component, avoids
  unnecessary coupling, and contains no unrequested refactoring or reformatting
  of unrelated sections.

### Tests and Companion Artifacts

- Verify that new logic, edge cases, and error branches are covered by tests,
  and that tests do not rely on fragile mocks, wall-clock time, network access,
  or random execution order.
- Check documentation synchronization when contracts or behavior change, as well
  as valid copyright and license metadata in new files.

## 3. Finding Format and Tone

- **Evidence and specificity:** For each finding, cite the exact location (file,
  function, or block), explain **why** it is a problem (which invariant breaks,
  which scenario fails, or what risk arises), and provide a concrete fix.
- **Separate facts from hypotheses:** Distinguish confirmed defects in the code
  from assumptions dependent on external context or undocumented invariants.
- **Objective, noise-free review:** Critique code and design decisions, not the
  author. Do not repeat the same issue across the entire diff without
  generalizing, and do not spend review attention on formatting handled
  automatically by project formatters and linters.

## 4. Intervention Boundaries

- **Analysis first:** By default, present a structured breakdown of findings by
  severity level first without rewriting unrelated code on your own.
- **Complete fixes on request:** When generating or modifying code, output the
  full file or target snippet without omissions such as `// ... rest of code`.
