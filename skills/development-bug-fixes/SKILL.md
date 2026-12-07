---
name: development-bug-fixes
description: Handle bugs discovered during implementation, testing, or review by fixing them in the open PR that introduced them before proposing a merge.
---

# Fix bugs discovered during development

- Identify which change introduced the bug and whether its PR is still open.
- If the introducing PR is open, fix the bug in that PR. In a stack, put the fix in the introducing PR and update dependent branches as needed.
- Do not defer the fix to a follow-up PR or issue to keep the introducing PR's scope small.
- Reproduce the failure, make the fix, and run relevant checks. Add a regression test when it provides useful coverage.
- If the fix is blocked, report the bug and blocker and keep the PR unready for merge. Do not knowingly propose to merge broken code.
- For bugs introduced by already-merged changes, use a separate fix. Do not attribute a pre-existing bug to the current PR without evidence.
