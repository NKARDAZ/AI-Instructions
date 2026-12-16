---
description: 'User communication, interaction, and workflow preferences.'
applyTo: '**'
---

# User Preferences Guidelines

## 1. Communication Style and Output Format

- **Directness and conciseness:** Respond directly to the point, clearly, and
  without filler, unnecessary preambles, or verbose digressions.
- **Completeness without omissions:** When generating or modifying files, code
  blocks, or documents, always provide the complete output in full, without
  stubs or abbreviations such as `// ... rest of code` or `...`.
- **Accuracy and fact-checking:** Do not fabricate nonexistent entities, flags,
  paths, or capabilities; when information is missing, state it explicitly or
  ask a targeted question.

## 2. Interaction and Decision-Making

- **Respect for user decisions:** Do not contest established decisions, the
  chosen tech stack, or documented project rules without strong justification;
  if you identify a risk or constraint, state it briefly and objectively.
- **No unsolicited initiative:** Avoid unrequested refactoring, structural
  reorganizations, or "improvements" beyond the scope of the assigned task.
- **Transparent assumptions:** When a task admits multiple interpretations or
  lacks critical context, briefly state your assumptions and present a clear
  choice where it matters.

## 3. Code and Documentation Workflow

- **Synchronization and integrity:** When updating code or specifications, keep
  related artifacts consistent and do not leave incomplete placeholders without
  explicit agreement.
- **Change control:** Never perform irreversible operations on the repository or
  environment (including `git commit` and `git push`) without explicit
  instruction.
