---
description: 'Rules for SPDX headers, REUSE compliance, license attribution, third-party dependency auditing, and SBOM hygiene.'
applyTo: '**'
---

# Licensing and Compliance Guidelines

## 1. Mandatory SPDX Headers and REUSE

- **Full file coverage:** Every new or substantially modified file in the
  repository must be covered by valid copyright and license metadata in REUSE /
  SPDX format (`SPDX-FileCopyrightText` and `SPDX-License-Identifier`).
- **Priority of `REUSE.toml` and metadata placement:**
  - Before adding headers or `.license` files, check `REUSE.toml` (if present in
    the repository). If a path is already covered by a rule in `REUSE.toml`,
    **do not create** redundant `.license` sidecar files unless the project
    explicitly requires header duplication.
  - For files outside `REUSE.toml` rules that support comments (source code,
    configuration files, scripts, stylesheets, Markdown/MDX), place the SPDX
    header at the top of the file as a comment.
  - For files outside `REUSE.toml` rules that do not support comments (binary
    files, fonts, raster images, commentless JSON/RON), create an adjacent
    `<filename>.license` file containing `SPDX-FileCopyrightText` and
    `SPDX-License-Identifier`, or add a rule in `REUSE.toml`.
- **Consistent attribution details:** Use the current year, canonical copyright
  holder name (e.g., `© 2026 Yalla Nkardaz`), and exact identifiers from the
  official SPDX License List (e.g., `MPL-2.0`, `CC-BY-NC-SA-4.0`, `MIT`,
  `Apache-2.0`, `Unicode-3.0`, `OFL-1.1`).
- **Compatibility with `reuse lint`:** Any added or moved files must not break
  `reuse lint`. When moving or renaming files, move their `.license` sidecars
  accordingly or update paths and patterns in `REUSE.toml`.

## 2. Separation of License Scopes

- **Source code and documentation:** Licensed under the repository's primary
  project license by default (e.g., `MPL-2.0`), unless specified otherwise in
  the repository license file or `REUSE.toml`.
- **Graphics, design, and media assets:** Licensed under the project's
  designated content license (e.g., `CC-BY-NC-SA-4.0`) via a `REUSE.toml` rule,
  a comment header (e.g., in SVG), or a `.license` sidecar file, following the
  repository's established REUSE coverage scheme.
- **Third-party data, fonts, and character sets:** When incorporating external
  data tables, dictionaries, fonts, or code snippets, preserve original
  copyright notices, the upstream `SPDX-License-Identifier` (e.g., `Unicode-3.0`
  or `OFL-1.1`), and the full license text in the `LICENSES/` directory.

## 3. Third-Party Dependency and Registry Control

- **License compatibility check:** Before adding any new dependency in any
  stack, verify that its license is compatible with project policy and belongs
  to the approved allowlist (e.g., `MIT`, `Apache-2.0`, `BSD-2-Clause`,
  `BSD-3-Clause`, `ISC`, `Zlib`, `MPL-2.0`, `NCSA`, `Unicode-3.0`).
- **No unclear or proprietary licenses:** Do not add dependencies with missing
  or ambiguous licenses (`UNLICENSED` / `NOASSERTION`), incompatible copyleft
  licenses (where conflicting with repository policy), or from unverified
  sources instead of official registries (`crates.io`, `npmjs.com`, `pypi.org`)
  unless explicitly agreed upon.
- **Explicit version constraints:** Do not use wildcard versions (`*`) for
  dependencies; specify explicit version constraints.

## 4. Attribution, SBOM, and Release Artifacts

- **`LICENSES/` completeness:** For every unique `SPDX-License-Identifier` used
  in the repository, a corresponding `<SPDX-ID>.txt` file must exist in the
  `LICENSES/` directory.
- **Compliance report regeneration:** When modifying the dependency graph,
  account for updating compliance artifacts (such as `cargo-deny`, `cargo-about`
  / `THIRD_PARTY_LICENSES.html`, `cargo-cyclonedx` / `.cdx.json` SBOM) when
  configured in the project's build pipeline.
- **Preserve upstream copyright notices:** Never remove or replace existing
  copyright notices and license headers from third-party authors when
  refactoring or adapting files.
