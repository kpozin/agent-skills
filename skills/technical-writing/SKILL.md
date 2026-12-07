---
name: technical-writing
description: Write or edit developer-facing technical prose, including developer and technical-user docs, README prose, tutorials, guides, reference prose, pull request titles and descriptions, and code review comments. Do not use for comments or documentation comments that live in source code; use code-comments instead.
---

# Technical writing

Use for developer docs, technical-user docs, READMEs, PR titles/descriptions, and code review comments. Do not use for source-code comments, doc comments, docstrings, or API comments attached to declarations; use `code-comments`.

This distills the Google Developer Documentation Style Guide. Google directly covers developer documentation; the PR and review rules are adaptations of the same prose principles, not claims about Google's internal PR conventions. Prefer precise, established technical terminology.

For a prose-quality review pass, apply `prose-review` after this skill's artifact-specific rules.

## Precedence

1. Follow repository, project, product, and organization conventions.
2. Follow language/ecosystem conventions.
3. Follow this skill where those are silent.
4. Prefer established usage in the technical domain.

Depart from a rule when accuracy or clarity improves. Do not replace an established technical term merely because another style guide prefers a newer synonym.

## Core rules

- Write for the reader's task or decision; put useful information early.
- Prefer active voice when the actor matters.
- Use present tense for stable behavior.
- In docs, normally address the reader as **you** and use imperative verbs for instructions.
- Use **user** for the user of software the reader builds or operates, not as a generic substitute for **you**.
- Prefer concrete nouns, precise verbs, and familiar words when equally precise.
- Use established jargon when it is clearest; define unfamiliar or overloaded terms.
- Keep terminology and capitalization consistent.
- Preserve exact spelling/case for identifiers, commands, paths, flags, fields, and literals.
- Avoid slang, idioms, culture-specific references, gratuitous humor, and filler such as *basically*, *simply*, and *just*.
- Do not invent behavior, rationale, guarantees, constraints, or verification results.

### Order conditions before dependent actions

Prefer:

> If the cache is disabled, omit `cache_size`.

For procedures, state prerequisites before the steps that depend on them. When useful, state the goal before the action: "To invalidate the credentials, restart the agent."

### Use modal verbs precisely

- **must** or an imperative: requirement
- **can**: supported ability, permission, or optional action
- **might**: uncertain outcome
- **Prefer**, **Consider**, or **We recommend**: optional recommendation

Avoid **should** when it obscures whether something is required. Avoid **will** for ordinary stable behavior when present tense is accurate.

### Keep sentences unambiguous

- Keep modifiers close to what they modify.
- Avoid long noun stacks when a clause is clearer.
- Repeat a noun instead of **it/this/that** when the referent is ambiguous.
- Use parallel grammar in lists.
- Split sentences with multiple independent conditions, exceptions, or actions.

### Format technical tokens

In Markdown, use backticks for identifiers, types, functions, fields, parameters, commands, flags, environment variables, filenames, paths, and literal values. Do not recase an identifier to make it fit English grammar; rewrite the sentence.

### Prefer durable wording in durable docs

Avoid unanchored **currently**, **new**, **now**, **latest**, **soon**, and **old** in long-lived docs. State behavior directly or anchor it to a version/date. Do not apply this mechanically to PRs or other inherently time-bound artifacts.

## Developer documentation

Write so readers can determine quickly whether a section applies, what to do, and what result to expect.

### Titles and headings

- Make headings descriptive and useful when scanned out of context.
- For tasks, prefer a base-form verb: **Configure request retries**.
- For concepts, prefer a noun phrase: **Retry behavior**.
- Avoid links, unnecessary punctuation, and trailing periods in headings.

### Open with useful information

Do not pre-announce the document or paraphrase its title. Start with the behavior, problem, prerequisite, or decision the reader needs.

Prefer: "The client retries idempotent requests after transient transport failures."

Avoid: "This document explains retry behavior."

### Procedures

- Use numbered lists for sequences; bullets for unordered collections.
- Start action steps with an imperative verb.
- Keep one primary action or decision per step.
- Put conditions/prerequisites before dependent actions.
- Put the observable result after the action when it helps verification.
- Mark optional steps clearly.
- Present the best default path first; include alternatives only for materially different constraints.

### Samples and links

- Introduce code or commands by stating their purpose, not merely "run the following command."
- Distinguish command input from output.
- Follow project/language code style in samples.
- Use descriptive link text that makes sense out of context; avoid "click here" and raw URLs when normal link text works.

### Lists and tables

Keep list items parallel and punctuation consistent. Use a table only when several comparable attributes make tabular scanning better than prose or a list.

## Pull request titles

Unless project conventions require another format:

- Use sentence case and no final period.
- Start with a base-form action verb.
- Name the affected behavior/component precisely.
- Describe the substantive change, not the act of editing files.
- Avoid vague titles such as *Update auth code*, *Various fixes*, or *Cleanup*.
- Follow required formats such as Conventional Commits.

Prefer: **Preserve request IDs across retries**.

If unrelated changes cannot be summarized coherently, consider whether the PR scope is too broad rather than hiding it behind a vague title.

## Pull request descriptions

The diff shows implementation details. Supply context the reviewer cannot cheaply recover from it. Include only what matters, such as:

- Problem, requirement, or previous behavior
- Intended behavior after the change
- Important approach, constraint, or trade-off
- Compatibility, migration, rollout, security, performance, or operational implications
- Exact verification performed
- Known limitations or deliberate follow-up

For structure, follow `pr-descriptions`.

Be concrete. Prefer "Expired access tokens attempt one refresh before returning `401`" over "Improves auth robustness."

Describe verification exactly; never infer or invent test coverage. Mention implementation details only when they explain a non-obvious choice, invariant, risk, or reviewer decision. Do not narrate the diff file by file.

## Code review comments

Review the code, not the person. A useful comment makes the issue, consequence, and requested action or question clear.

### Lead with the issue

For a verified defect, state it directly and include the triggering condition when relevant:

> With an empty `routes` list, `routes[0]` panics before the fallback runs. Handle the empty case before indexing.

Connect concerns to a concrete consequence: incorrect result, crash, race, leak, security/privacy exposure, compatibility break, performance regression, operational ambiguity, or maintenance hazard.

### Calibrate certainty

- Use declarative language for verified problems.
- Ask a precise question when information is genuinely missing.
- Label optional preferences as **Suggestion:** or equivalent.
- Do not disguise a requirement as a vague question.
- Do not present personal taste as a defect.

Ground style requests in project/language conventions, nearby consistency, a concrete readability or maintenance problem, or a measurable behavioral property.

### Keep comments actionable

A strong review comment usually contains:

1. Relevant condition or code path
2. Concrete problem/consequence
3. Required change, suggested change, or precise question

Prefer one issue per comment. For repeated issues, leave a summary plus representative examples instead of duplicating the same prose. Avoid sarcasm, blame, rhetorical questions, and performative politeness.

## Agent workflow

1. Identify the artifact: docs, PR, or review comment.
2. Identify the reader and task/decision.
3. Extract factual claims from the available code, diff, issue, tests, or context.
4. Fix technical ambiguity before grammar.
5. Move prerequisites/conditions before dependent instructions.
6. Replace vague verbs and ambiguous pronouns.
7. Remove filler, repetition, and unnecessary implementation narration.
8. Normalize terminology, capitalization, code formatting, headings, and lists.
9. Apply the artifact-specific rules above.
10. Re-read for unintended changes in technical meaning.

When shortening, do not remove a condition, limitation, exception, unit, actor, or causal link merely to reduce word count.

## Final check

- Main point appears early.
- Actor is clear where it matters.
- Stable behavior uses present tense.
- Requirements and recommendations are distinguishable.
- Terms match the repository/domain.
- Identifiers/literals exactly match source material and use code formatting in Markdown.
- Every factual claim is supported.
- PR prose adds context rather than narrating the diff.
- Review feedback is concrete, consequential, calibrated, and actionable.

## Source basis

Google Developer Documentation Style Guide, especially: About this guide, Highlights, Voice and tone, Second person and first person, Active voice, Present tense, Sentence structure/clause order, Write for a global audience, Prescriptive documentation, Headings and titles, Procedures, Lists, Code in text/code samples, and cross-reference guidance.

Canonical source: https://developers.google.com/style
