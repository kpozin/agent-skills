---
name: stack-pr-descriptions
description: Use when updating pull request descriptions for a stacked PR chain so every PR includes the same ordered Stack section with full PR URLs in merge order.
---

# stack-pr-descriptions

Update every PR in the stack with the same section at the bottom of the PR description:

```markdown
## Stack
1. <pr URL>
2. <pr URL>
3. ...
```

Rules:

- Order the list by merge order, earliest-to-latest.
- Use full PR URLs, not `#123`, so multi-repo stacks work.
- Do not remove PRs from the list after they merge.
- Do not use Markdown links.
- Do not restate PR titles or add commentary after each URL.
- Do not add commentary such as "<-- this PR".
- Add concise comments below the stack only for deployment dependencies or non-PR tasks that must be slotted into the stack.
