---
name: review-gauntlet
description: Use to drive an iterative review/fix loop for a specified diff, branch, or PR. Spawn a subagent reviewer using standard PR review criteria plus strict-code-review, validate findings critically, check PR comments and CI when a PR exists, address valid findings, commit and push fixes, and repeat in the same subagent session until no substantive review findings remain.
---

# review-gauntlet

Run a review loop, not a one-shot review.

## Loop

1. Identify the exact review target: diff, branch, commit range, or PR.
2. If there is a PR, inspect PR comments/reviews and CI failures.
3. Spawn one fresh-context subagent reviewer session. Give it only the problem statement and base, and ask it to derive the simplest credible change before it sees the target. Constrain first-pass reads to the base revision or an isolated base snapshot so the current worktree cannot expose the target.
4. Then give it the exact review target and relevant PR discussion or CI results. Ask it to compare the target with its base-driven design and review with standard PR criteria plus `strict-code-review`. Do not summarize the implementer's rationale or conclusions for it; let it inspect the raw artifacts.
5. If a PR exists, post every round's findings on it before addressing or dismissing them. Use inline review comments for findings tied to specific lines and PR comments for broader findings.
6. Critically validate every finding and any clean result:
   - Do not assume each finding is valid.
   - Do not assume each "optional nit" is actually optional.
   - Prioritize realistic failure modes. Do not add complexity for purely theoretical edge cases unless they have security implications.
   - Treat tech debt introduced by the current change as in scope.
7. Address *valid* findings. Do not defer current-change debt.
8. Fix valid bugs using red-green TDD.
9. Run focused validation, then commit and push.
10. Have the implementer reply to each finding's PR comment with the fix and relevant commit, or the reason for dismissal. Resolve review threads as appropriate once addressed or dismissed; leave outstanding concerns open.
11. Send the updated diff back to the same subagent session.
12. Repeat until the reviewer is satisfied or only bikeshedding/nitpick comments remain.

DO NOT BALLOON THE SCOPE. If you find yourself playing whack-a-mole with reviewer findings, take a step back and consider a holistic solution. Maybe your initial approach was fundamentally flawed? Do you need to do more research and then redesign?

## Reviewer Prompt

Use a prompt like:

```text
Problem statement: {problem statement}
Base: {base}

Before seeing the implementation, inspect only the base revision and derive the simplest credible change that satisfies the required outcomes and constraints.
```

Then follow up in the same session:

```text
Target: {target}
Now inspect the raw target and relevant PR feedback or CI. Compare it with your base-driven design, then review it with standard PR review criteria plus strict-code-review. Do not invent theoretical edge cases or balloon the scope.
Return findings with file:line references and a coverage checklist.
```

Keep the same reviewer session for all follow-up passes so it retains context about earlier findings and fixes.
