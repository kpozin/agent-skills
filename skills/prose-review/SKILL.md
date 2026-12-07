---
name: prose-review
description: Use for reviewing or editing prose in design docs, documentation, code comments, PR titles, and PR descriptions. Enforce concise, clear human English; remove LLMisms, throat-clearing, invented jargon, awkward phrasing, giant paragraphs, excessive code spans, intra-PR history, and poor PR-description structure.
---

# prose-review

Prioritize conciseness and clarity. Do not preserve brain dumps.

## Routing

Use this as a prose-quality review overlay. For artifact-specific rules, also apply:

- `code-comments` for source comments, doc comments, docstrings, and API comments attached to declarations.
- `technical-writing` for docs, READMEs, guides, PR titles, and code review comments.
- `pr-descriptions` for PR descriptions.

## General

- Use literate human English; avoid LLMisms such as `seam`, `genuine(ly)`, `honest(ly)`, and `belt-and-suspenders`.
- Remove throat-clearing, invented jargon, invented metaphors, and awkward compound nouns.
- Avoid Claude-isms.
- Fix grammar, missing relative pronouns, and clumsy phrasing.
- Do not use `regression` as shorthand for `regression test`. Use `regression` only for a returning bug or a statistical regression.
- Break giant paragraphs; avoid rivers of inline code spans.

## Comments

- Do not restate obvious code.
- Prefer saying what the code is; avoid comments framed mainly around what it is not.
- Remove intra-PR commentary and change history.
- Document non-obvious public symbols and private functions with complicated logic.

## PR Titles And Descriptions

Check PR text against `pr-descriptions`: important information first, a clear hierarchy, no intra-PR history, no file lists, and no test counts.

## Output

For reviews, list findings with file:line links when source locations exist, then give a concise rewrite or rule-backed suggestion. For edit requests, provide the revised prose first and keep notes minimal.
