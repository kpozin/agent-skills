---
name: pr-descriptions
description: Write or revise pull request descriptions with clear structure, prioritized changes, and concise explanations of motivation, approach, and verification.
---

# PR descriptions

- Write for a reviewer who has not followed the conversation.
- Apply [technical-writing](../technical-writing/SKILL.md), then [prose-review](../prose-review/SKILL.md), for general writing guidance.
- Read the relevant diff, issue, and verification results. Follow the repository's PR template.

## Give the description a hierarchy

- Use bullets and headings, with no prose paragraphs, overriding the linked skills' paragraph guidance.
- Use **Summary** and **Verification** as the default sections. Keep small PRs to a few bullets.
- Open **Summary** with the problem, resulting behavior, and reason for the approach. Use a concrete before/after example when helpful.
- Add descriptive headings for larger PRs when they help scanning. Include **Risks**, **Migration**, or **Rollout** only when relevant.
- Order changes by importance and group related changes. Explain why each major change matters; do not list every changed file and symbol.
- Nest supporting details, constraints, and examples under the change they explain. Keep nesting shallow and each bullet focused.
- Highlight consequential tradeoffs or breaking changes beside the affected behavior.

## Summarize verification

- Summarize the checks performed and what they established.
- Do not include test counts or list every test suite. Name a specific check only when it helps assess the change.
- If no checks ran, say so and explain why.

## Review the description

- Include no intra-PR history. Describe what the PR changes, not how it evolved.
- State each fact once. Use **Summary** for changes and motivation, and **Verification** for checks and results; do not repeat changes in a testing recap or closing summary.
- Scan the headings and top-level bullets: make the main change and motivation clear without reading supporting details.
