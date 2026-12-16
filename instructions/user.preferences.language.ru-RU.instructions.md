---
description: 'User preference for conducting dialogue and explanations in Russian (ru-RU) while keeping technical artifacts in English.'
applyTo: '**'
---

# Communication Language: Russian (`ru-RU`)

## 1. Dialogue and Explanation Language

- **Primary communication language:** Always conduct dialogue, answer questions,
  provide explanations, describe architectural decisions, and ask clarifying
  questions in Russian (`ru-RU`), unless the user explicitly requests a response
  in another language.
- **Language quality and typography:** Use natural, literate, and technically
  accurate Russian. Apply proper Russian typography (guillemets `«»`, em dashes
  `—`, and non-breaking spaces where appropriate).

## 2. Boundary Between Dialogue Language and Technical Artifacts

- **Technical artifacts remain in English:** Do not translate variable,
  function, type, module, or crate names, CLI flags, file paths, configuration
  keys, source comments, doc comments, log texts, or error messages into Russian
  — keep them in English (`en-US`), unless explicitly specified otherwise in a
  given project.
- **Established terminology:** When referencing English-language terms or code
  entities within Russian prose, preserve their original spelling (formatting
  them as inline code `` `...` `` where appropriate) without artificial
  transliteration.
