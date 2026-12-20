---
description: 'Documentation typography rules: quotes, dashes, numbers and units, non-breaking spaces, special symbols, Markdown/MDX exclusions, and diff scope control.'
applyTo: 'docs/**/*.md, docs/**/*.mdx, **/README*.md, **/CHANGELOG*.md'
---

# Documentation Typography Guidelines

## 1. Scope and Language Norms

- **Language-driven norms:** Select typographic rules according to the natural
  language of each document (`en-US`, `ru-RU`, or another target language), not
  the repository default or agent UI language.
- **No cross-language mixing:** Do not mix punctuation or spacing norms from
  different languages within a single document.
- **Diff scope control:** For targeted edits, apply typographic rules to new and
  modified text without rewriting unrelated sections of the file on your own;
  perform bulk normalization only when explicitly requested.
- **Complete output:** When generating or editing documentation files or
  snippets, always output the full target block without stubs such as
  `// ... rest of text`.

## 2. Quotation Marks

- **English (`en-US`):** Use curly double quotes `“...”` for primary quotations
  and curly single quotes `‘...’` for nested quotations; do not use straight
  quotes `"` or `'` in regular documentation text.
- **Russian (`ru-RU`):** Use French guillemets `«...»` for primary quotations
  and German-style quotes `„...“` for nested quotations; do not use straight
  quotes `"` or `'` in regular documentation text.
- **Other languages:** Follow the document language's national standard (for
  example, `„...“` / `‚...‘` in German, or French spacing conventions where
  applicable).
- **Code and identifiers:** Keep literal syntax and ASCII characters intact
  inside `` `...` `` and fenced code blocks; do not substitute typographic
  quotation marks there.

## 3. Dashes, Hyphens, and Minus

- **Hyphen (`-`, U+002D):** Use only for hyphenated compounds, prefixes before
  uppercase letters or numerals where required by norm, and line breaks inside
  words — never as a substitute for a dash.
- **En dash (`–`, U+2013):** Use for numeric, date, and page ranges according to
  the style guide.
- **Em dash (`—`, U+2014):** Use for parenthetical breaks and attributions; in
  `en-US` follow the project's chosen style consistently (closed `word—word` or
  spaced), and in `ru-RU` surround with spaces (`слово — слово`).
- **Minus sign (`−`, U+2212):** Use `−` for negative numbers and mathematical
  subtraction instead of `-` or `–`.

## 4. Numbers, Units, and Non-Breaking Spaces

- **Break protection:** Use a non-breaking space (`\u{00A0}`, U+00A0) or narrow
  no-break space (`\u{202F}`, U+202F) where a line break would split tightly
  coupled elements.
- **English (`en-US`):** Use non-breaking spaces between numbers and units and
  in fixed pairings where the project style guide prescribes them.
- **Russian (`ru-RU`):** Keep initials with surnames
  (`И.\u{00A0}И.\u{00A0}Иванов`), numbers with units (`10\u{00A0}KiB`,
  `5\u{00A0}MiB`, `20\u{00A0}ms`), markers and section references (`№\u{00A0}5`,
  `§\u{00A0}2`, `раздел\u{00A0}2`, `профессор\u{00A0}Иванов`), short
  conjunctions/prepositions (`в`, `и`, `к`, `о`, `с`, `у`, `а`), particles
  (`бы`, `ли`, `же`), and common abbreviations (`т.\u{00A0}д.`, `т.\u{00A0}п.`,
  `см.`, `стр.`, `г.`, `гг.`, `вв.`) attached to their anchor word.
- **SI, binary prefixes, and separators:** Distinguish decimal (`kB`, `MB` /
  `кБ`, `МБ`) and binary (`KiB`, `MiB` / `КиБ`, `МиБ`) units, avoid trailing
  periods in unit abbreviations (`mm`, `ms`, `KiB`), and match decimal
  separators to the text language (period in `en-US`, comma in `ru-RU`, unless a
  specification mandates otherwise).

## 5. Text Structure, Special Symbols, and Markup Exclusions

- **Headings and lists:** Omit terminal periods in headings; keep list
  punctuation consistent (either short fragments without periods across all
  items, or full sentences with periods).
- **Core glyphs and UI paths:** In documentation text, prefer `…` (U+2026) over
  `...`, `×` (U+00D7) for dimensions and multiplication, `≈` (U+2248) for
  approximation, `§` for section references where idiomatic, and arrows (`→`,
  `←`, `↑`, `↓`) over `->` / `=>` in regular text and UI path descriptions
  (`File → Open`, `Settings → Editor`).
- **Protected Markdown / MDX zones:** Do not apply typographic substitutions
  inside inline code, fenced blocks, YAML frontmatter, URLs and links, heading
  anchors, HTML/JSX attributes, MDX expressions (`{...}`), directives
  (`:::...`), or table alignment markers.
- **Verification and linters:** Before finalizing, check quotes, dashes, units,
  and spaces against the document's language norm, and verify that formatters or
  linters (`prettier`, `markdownlint`, `rumdl`) do not strip non-breaking spaces
  or corrupt characters.
