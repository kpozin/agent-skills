---
name: code-comments
description: Write or edit prose maintained in source code, including inline comments, block comments, doc comments, docstrings, and API documentation comments attached to declarations. Do not use for external docs, pull request text, or code review feedback; use technical-writing instead.
---

# Code comments

Use for inline/block comments, doc comments, docstrings, and public API comments attached to source declarations. Do not use for READMEs/guides, PR text, or review feedback; use `technical-writing`.

This distills Google's API reference code-comment guidance plus relevant general prose rules. Prefer precise, established technical terminology.

For a prose-quality review pass, apply `prose-review` after this skill's artifact-specific rules.

## Precedence

1. Repository/project conventions.
2. Language-specific comment/doc-comment conventions.
3. Documentation-generator requirements.
4. This skill.
5. Established technical-domain usage.

Do not apply a prose rule mechanically when it conflicts with established language conventions or reduces precision.

## Core principle

Comments are part of the program's maintenance interface. Explain information the code does not express clearly enough on its own.

Useful comments explain:

- Why a non-obvious implementation is necessary
- Invariants or preconditions
- Contracts not represented by the type system
- Units, ranges, encodings, sentinels, or special values
- Ownership/lifecycle constraints
- Concurrency, ordering, atomicity, or synchronization constraints
- Side effects or externally visible behavior
- Workarounds and the conditions that require them
- Subtle failure modes
- Why an apparently simpler implementation is wrong
- Public API behavior callers cannot infer from the declaration

Avoid narrating syntax.

Prefer:

```rust
// Keep the old generation alive until all readers have dropped their handles.
retired.push(current);
```

Avoid:

```rust
// Add current to retired.
retired.push(current);
```

## Prose rules

- Put the important semantic information first.
- Prefer active voice when the actor matters.
- Use present tense for current behavior and invariants.
- Prefer concrete nouns, precise verbs, and established technical terms.
- Keep comments concise without dropping necessary conditions or constraints.
- Preserve exact identifier/literal spelling and casing.
- Do not invent rationale, guarantees, failure behavior, historical context, or constraints.
- Avoid vague pronouns when the referent is ambiguous.
- Avoid mental-state metaphors when precise software verbs work better: *accepts*, *rejects*, *parses*, *returns*, *detects*, *retries*, *waits*, *fails*.

## Explain why, not ordinary code mechanics

Assume maintainers can read routine code. Comment when context or reasoning is not locally evident: external requirements, hidden invariants, races, compatibility constraints, protocol/file-format rules, non-obvious performance trade-offs, or deliberate deviations from the obvious implementation.

Avoid comments equivalent to "increment the counter," "loop over the items," or "return the result" unless they explain a non-obvious semantic meaning.

## Keep comments local and current

- Place a comment near the code/declaration it explains.
- Update or remove it when the code invalidates it.
- Do not use ordinary comments as a historical changelog; version control records history.
- Avoid *currently* or *for now* unless the temporary state is intentional and actionable.
- For a workaround, state the removal condition; include an issue reference when project conventions support it.
- Never preserve a stale comment merely because it was once correct.

## Use exact technical names

Use the language's supported syntax for code/API references. Do not pluralize or recase an identifier itself; add a normal noun around it when needed, for example, "`Widget` instances."

## Public API documentation comments

Document behavior callers need to use the API correctly. Follow project/language rules for which declarations require documentation.

### Types and classes

Start with a concise statement of purpose or role. Add relevant lifecycle/ownership rules, thread-safety, construction constraints, relationships to other types, or a short example when the API is otherwise hard to understand.

Do not merely restate the type name.

### Functions and methods

Start with what the operation does, in present tense. Document non-obvious:

- Preconditions
- Side effects/mutations
- Blocking or asynchronous behavior
- Ordering guarantees
- Thread-safety requirements
- Failure behavior
- Idempotency/retry semantics
- Units, ranges, encodings
- Relationships to other APIs

Do not paraphrase the signature when names and types already express the information.

### Parameters

Document meaning that the name/type do not fully specify, especially:

- Units or valid ranges
- Accepted/special values
- Empty/null/sentinel behavior
- Ownership/lifetime expectations
- Defaults
- Interactions with other parameters

For non-obvious booleans, state behavior for `true` and `false`. Avoid tautologies such as "`timeout`: The timeout."

### Return values

Describe what information is returned and non-obvious special cases. Clarify sentinels/empty results, ownership/lifetime, caching/borrowing/copying/allocation, or normal absence when those distinctions matter.

### Errors and exceptions

Document failures callers are expected to handle or that constrain correct use. State the triggering condition, not only the error type.

Prefer:

> Returns `Err(NotFound)` if no route has the requested name.

Do not imply exhaustive failure behavior unless the contract guarantees it.

### Constants, fields, and enum values

Explain semantic meaning, units, ranges, defaults, special values, or relationships that are not obvious from the declaration. Do not merely expand the identifier into a sentence.

### Deprecations

Tell callers what to do next. Include the replacement API, migration action, important behavioral differences, and a version/removal milestone only when the project has a reliable commitment.

## Conditions and modality

Put conditions before dependent instructions or consequences when that improves scanning.

- **must**: requirement
- **can**: supported ability/permission
- **might**: uncertainty
- Present-tense declarative statement: guaranteed normal behavior

Avoid **should** when it leaves callers unsure whether violating the statement is invalid, unsafe, discouraged, or merely stylistic.

## Structure

- Keep a one-line comment on one line when readable and consistent with project style.
- Use paragraphs when the contract has independent constraints or rationale.
- Use lists only when supported by the doc system and they improve scanning.
- Make the first sentence of a public API comment independently useful; generators often surface it as a summary.
- Keep one coherent semantic subject per nearby implementation comment.

## TODO/FIXME comments

Follow repository conventions. A useful task comment gives enough context for future action: what remains, why the temporary state exists, the removal condition, and an owner/issue reference when required.

Avoid vague placeholders such as `TODO: fix this` or `TODO: clean up later`. Do not create a TODO to defer a correctness issue that must be fixed now.

## Agent workflow

1. Read enough surrounding code to understand the behavior.
2. Identify information not already clear from code/types.
3. Determine whether the audience is maintainers, API callers, or both.
4. Preserve conditions, invariants, units, failure cases, and lifecycle constraints.
5. Remove syntax narration and redundant restatement.
6. Use present tense and precise technical verbs.
7. Preserve exact identifiers and project terminology.
8. Apply language/doc-generator conventions.
9. Check that the comment matches the implementation and public contract.
10. Do not fill gaps with plausible-sounding rationale or guarantees.

## Final check

- Adds semantic information not obvious from code.
- First sentence states the useful point early.
- Stable behavior uses present tense.
- Preconditions/invariants are explicit where needed.
- Parameters describe meaning rather than merely names/types.
- Return/failure behavior is precise without unsupported guarantees.
- Identifiers exactly match the code.
- Language/repository doc-comment conventions are followed.
- No historical or speculative claim was invented.
- Temporary/workaround comments indicate when they stop applying.

## Source basis

Google Developer Documentation Style Guide, primarily **API reference code comments**, plus About this guide/Highlights, Active voice, Present tense, Sentence structure, Code in text, Code samples, and Write for a global audience.

Canonical sources:

- https://developers.google.com/style
- https://developers.google.com/style/api-reference-comments
