---
description: 'Project-agnostic rules for creating, structuring, maintaining, and synchronizing bilingual documentation (en-US / ru-RU).'
applyTo: 'docs/**, **/*.md, **/*.mdx'
---

# Documentation Maintenance Guidelines

## 1. Purpose and Status of Documentation

- **Source of intent, not dogma:** Documentation captures architecture,
  contracts, data models, terminology, accepted decisions, and user scenarios.
  Rely on it as foundational context during design and development, while
  recognizing that code and requirements may evolve faster than written specs.
- **Priority of working implementation on conflict:** If working code or
  up-to-date architectural changes diverge from documentation, **never**
  silently revert or "fix" code solely to match outdated text.
- **Discrepancy resolution protocol:** Upon detecting a contradiction between
  code, tests, configurations, and documentation:
  1. Explicitly record the discrepancy and identify the affected files on both
     sides.
  2. Offer the user a clear choice: update the documentation to reflect the
     current implementation, or adjust the code to match the documented
     specification.
  3. Do not introduce assumptions into normative specification sections until
     confirmed.

## 2. Bilingualism and Synchronization (`en-US` and `ru-RU`)

- **Mandatory parallelism:** All project documentation is maintained
  concurrently in two languages — English (`en-US`) and Russian (`ru-RU`),
  unless a specific project explicitly defines otherwise.
- **Mirrored structure:** Language branches must maintain an identical directory
  hierarchy, file names, and section structure so that every link or document
  maps unambiguously across languages (e.g., `docs/en/...` and `docs/ru/...` or
  a project-established scheme with language subdirectories/suffixes).
- **Atomic translation updates:** Any change to semantic content, structure,
  tables, diagrams, or examples in one language variant must be accompanied by a
  synchronous update to the second variant within the same task. Never leave one
  language "for later."
- **Terminological consistency:** Maintain consistent translations of key domain
  terms across the entire document corpus. Keep technical identifiers, type
  names, field names, CLI flags, environment variables, and code snippets in
  their original form (`en-US`) in both language versions.
- **Completeness of output:** When creating or editing a document, always output
  its full text without omissions such as `<!-- rest of document unchanged -->`
  or `...`.

## 3. Structure and Organization of the Document Corpus

- **Default directory:** Place documentation in `docs/` (unless another layout
  is established in the repository root or configuration files).
- **Separation by audience and purpose:** Do not mix disparate levels of
  abstraction within a single file. Logically organize the corpus into distinct
  categories:
  - **Overview and entry point (`README.md`, `index.md`):** system purpose, key
    capabilities, quick start, and navigation across the rest of the
    documentation.
  - **Glossary and terminology (`terms.md` / `glossary.md`):** rigorous
    definitions of core entities and boundaries between adjacent concepts;
    serves as the primary source of truth for naming across code and prose.
  - **Architecture and internals (`architecture/`):** module/component
    boundaries, dependency graph, data flows, lifecycle, platform abstractions,
    and accepted trade-offs.
  - **Format, API, and data model specifications (`specs/` / `reference/`):**
    configuration schemas, interface contracts, validation rules, file formats,
    error codes, and invariants.
  - **Guides and workflows (`guides/`):** step-by-step instructions for
    building, configuring, extending, and executing common workflows.
  - **Changelog and decision records (`CHANGELOG.md`, `adr/`):** release
    history, migration notes, and significant Architecture Decision Records
    (ADRs) documenting rationale.
- **No duplicate sources of truth:** Every rule, schema, or definition must have
  a single canonical document. Elsewhere, provide a brief summary and a
  cross-reference rather than duplicating lengthy specifications.
- **No artificial fragmentation:** Do not proliferate empty or microscopic files
  merely to populate a directory tree. Create a new document only when a topic
  has standalone scope and a clear area of responsibility.

## 4. Epistemic Rigor and Assertion Status

- **Clear separation of statuses:** In technical specifications and
  architectural documents, do not conflate confirmed reality with drafts or
  ideas. Explicitly distinguish:
  - **Approved / Implemented:** active contracts, confirmed formats, and
    behavior of existing code.
  - **Proposed / In Progress:** designed mechanisms and architectural options
    not yet finalized as a standard.
  - **Open Questions:** unresolved forks, known limitations, and future
    extension points.
- **Marking deprecated materials:** Historical drafts, earlier format revisions,
  and legacy concepts must not appear as current specifications. Move them to an
  archive section or explicitly mark their status, revision, and applicability
  in the document header (e.g., "for reference data examples only").
- **Code verification of claims:** Before documenting function behavior,
  configuration formats, precedence rules, or platform support, verify them
  against the actual implementation and tests in the repository. Never describe
  nonexistent flags, commands, or guarantees as operational.

## 5. Style, Formatting, and Precision

- **Concreteness and technical density:** Write clearly, rigorously, and without
  marketing fluff. Prefer precise statements, parameter tables, lists of
  invariants, and verifiable examples over broad generalizations.
- **Alignment with project micro-typography and style:** Adhere to project
  conventions for headings, lists, quotation marks, dashes, non-breaking spaces,
  and Markdown/MDX linters (when `.editorconfig`, `rumdl`, `markdownlint`,
  `prettier`, or equivalents are configured).
- **Valid examples:** All configuration snippets, CLI commands, requests, and
  code examples in documentation must be syntactically valid, conform to the
  current schema/API version, and contain no fabricated placeholders where a
  working example is expected.
- **Link integrity:** When renaming, moving, or deleting any file or heading,
  verify and update all internal relative links across both language versions
  (`en-US` and `ru-RU`).
- **Metadata and licensing:** When creating new documentation files, adhere to
  project conventions for headers, metadata, and copyright/licensing notices
  (such as SPDX comments or `.license` sidecar files when REUSE is enforced).

## 6. Documentation Update Triggers During Development

When modifying the codebase, evaluate whether `docs/` requires updates if the
task affects:

- public APIs, CLI interfaces, configuration formats, or data schemas;
- architectural boundaries between modules, the dependency graph, or processing
  pipelines;
- domain terminology or core data models;
- supported platforms, system requirements, build dependencies, or licensing
  terms;
- system behavior on errors, edge cases, or version migrations.

If any of the above are affected, either update the relevant sections in both
languages alongside the code or explicitly list the documents requiring updates
for the user.
