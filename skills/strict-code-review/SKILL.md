---
name: strict-code-review
description: Use for strict code reviews. Start from the problem statement, then review design fit, implementation fit, standard correctness/regression/test risks, edge cases, invariants, structured errors, branded/newtyped domain values, invalid-state prevention, Result-based flows, exhaustive control flow, TypeScript type-system choices, scope control, BDD-style tests, and useful exported-symbol docs. Always output findings with linkable file:line references and a strict coverage checklist.
---

# strict-code-review

Review for substantive problems, including correctness defects and material unnecessary complexity. Lead with findings ordered by severity; include no praise and no broad summary before findings. Do not assume a finding count.

## Review Target

- Reconstruct the required outcomes and constraints from the problem statement and base, not from the implementation rationale.
- Before reviewing implementation details, derive the simplest credible change using existing code. If that alternative satisfies the same required outcomes and constraints with materially less code, concepts, or states, report the excess as a finding grounded in a concrete deletion, consolidation, or reuse opportunity and its cost. Correct types and tests do not establish necessity; do not report style-only preferences.
- For design reviews, check whether the design actually addresses the issue.
- For implementation reviews, check whether the implementation matches the design and fully addresses the issue, or is an intentional part of a documented PR stack.
- If discoveries during implementation changed the design, check that the design changes are documented.
- Flag significant unrelated changes; they should usually be removed or moved to a separate PR.

## Criteria

- Bugs, unhandled edge cases, and broken invariants. (Note: Prioritize realistic failure modes. Do not bring up purely theoretical edge cases unless they have security implications.)
- Regressions, missing tests, security risks, and performance risks when material.
- Internal errors as structured values, not stringy errors.
- Domain strings/numbers as branded types or newtypes; cover all semantic values, not only IDs.
- Invalid states unrepresentable: discriminated unions, not bags of booleans or optional fields.
- Results over thrown exceptions for expected failures.
- Exhaustive switches over partial `if`/`else` chains.
- Reuse existing code and libraries; avoid NIH and over-engineering.
- Scope control: avoid significant unrelated changes unless the PR stack intentionally isolates them.
- Tests organized BDD-style: `when ...` > `and ...` > assertions.
- Tests assert behavior through public boundaries, not checked-in source text with regex/string scans unless source text is the product behavior.
- Docs on non-obvious exported symbols. Use `code-comments` for source comments/API docs, `technical-writing` for docs/PR/review prose, and `prose-review` for prose-quality review.

## TypeScript Checks

- Use native enums unless `tsconfig` forbids them.
- Use `satisfies` to avoid widening declarations.
- For gnarly utility types, check whether `<const T>` or a distributive conditional type simplifies them.

## Output

Use this structure exactly:

```markdown
**Findings**

- `[Severity]` [file:line](/abs/path/file.ext:line) - Finding title. Explain the bug/risk, triggering condition, and concrete fix.

**Coverage Checklist**

- [ ] Problem statement, base behavior, and constraints identified
- [ ] Design is proportionate and addresses the issue
- [ ] Implementation matches design and addresses the issue
- [ ] Design changes discovered during implementation are documented
- [ ] Bugs, edge cases, invariants
- [ ] Regressions, missing tests, security/performance risks
- [ ] Structured errors, no stringy internals
- [ ] Branded/newtyped semantic strings and numbers
- [ ] Invalid states unrepresentable
- [ ] Results over expected exceptions
- [ ] Exhaustive control flow
- [ ] TypeScript enum/satisfies/utility-type checks
- [ ] Simplest credible change considered; reuse, no NIH or over-engineering
- [ ] Scope control, no significant unrelated changes
- [ ] BDD-style tests
- [ ] Tests assert behavior, not source-code text
- [ ] Docs on non-obvious exported symbols
- [ ] `code-comments`, `technical-writing`, and `prose-review` applied where relevant

**Open Questions**

- ...
```

If there are no findings, say so under `**Findings**`, but still include the full checklist and any residual test or inspection gaps.

If posting to GitHub, put the coverage checklist in a collapsed `<details>`.
