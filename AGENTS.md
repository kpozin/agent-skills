# Agent Guidelines

This repository stores cross-agent skills: concise, reusable instruction bundles intended to work across agent runtimes.

## Skill Layout

- Place each skill in `skills/<skill-name>/`.
- Use lowercase, hyphenated skill names.
- Keep each skill self-contained.
- Include a `SKILL.md` at the root of every skill folder.
- Add optional bundled resources only when they materially improve repeatability:
  - `scripts/` for deterministic tools.
  - `references/` for detailed context loaded on demand.
  - `assets/` for reusable templates or media.

## Writing Standards

- Keep `SKILL.md` short and procedural.
- Put trigger conditions in the frontmatter `description`.
- Prefer imperative instructions.
- Do not add auxiliary docs inside individual skill folders unless a runtime requires them.
- Use ASCII unless a specific skill needs otherwise.

## Validation

- Before committing a skill, check that `SKILL.md` has valid YAML frontmatter with `name` and `description`.
- Run any scripts included with a skill at least once.
- Keep validation artifacts out of the repository unless they are intentional fixtures.
- Set executable bits with `chmod u+x`, not broad `+x`.
