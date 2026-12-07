# Agent Skills

Skills for AI coding agents, covering code design, code review, technical writing, and shell and tooling pitfalls. Each skill is a folder under `skills/` with a `SKILL.md` file. Agents that support the `SKILL.md` format load a skill when its frontmatter `description` matches the task.

## Install

Copy or link the skill folders you want into your agent's skills directory; your agent's documentation gives its location.

Some skills name others, so install related skills together. For example, `review-gauntlet` uses `strict-code-review`, and `pr-descriptions` builds on `technical-writing` and `prose-review`.

## Skills

### Code and design

- [`type-driven-design`](skills/type-driven-design/SKILL.md): Define contracts, domain types, typed failures, and state machines before implementation.
- [`framework-first`](skills/framework-first/SKILL.md): Check what the pinned framework version provides before writing custom parsers, routers, serializers, clients, or adapters.
- [`one-way-door-decisions`](skills/one-way-door-decisions/SKILL.md): Get the user's decision on unspecified choices with major complexity, performance, or monetary costs.

### Review

- [`strict-code-review`](skills/strict-code-review/SKILL.md): Review a change against its problem statement and report findings with a coverage checklist.
- [`review-gauntlet`](skills/review-gauntlet/SKILL.md): Run a review-and-fix loop with a reviewer subagent until no substantive findings remain.
- [`ui-review`](skills/ui-review/SKILL.md): Review UI changes from mobile and desktop screenshots of the affected screens and states.
- [`development-bug-fixes`](skills/development-bug-fixes/SKILL.md): Fix bugs found during development in the open PR that introduced them.

### Writing

- [`technical-writing`](skills/technical-writing/SKILL.md): Write developer docs, READMEs, PR titles, and code review comments.
- [`code-comments`](skills/code-comments/SKILL.md): Write source comments and API doc comments that add what the code does not say.
- [`prose-review`](skills/prose-review/SKILL.md): Review prose for concision and clarity, and remove LLMisms.
- [`pr-descriptions`](skills/pr-descriptions/SKILL.md): Structure PR descriptions around the problem, the changes, and their verification.
- [`stack-pr-descriptions`](skills/stack-pr-descriptions/SKILL.md): Add the same ordered list of PR URLs to every PR in a stack.

### Tools

- [`ast-grep`](skills/ast-grep/SKILL.md): Use ast-grep for structural search and codemods when text matching is too brittle.
- [`zsh`](skills/zsh/SKILL.md): Avoid bash habits that break in zsh, such as relying on word splitting or passing unquoted globs.

## Attribution

`technical-writing` and `code-comments` adapt guidance from the [Google developer documentation style guide](https://developers.google.com/style), which is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## License

[MIT](LICENSE)
