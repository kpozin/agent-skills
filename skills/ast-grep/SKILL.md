---
name: ast-grep
description: Use ast-grep for structural search, refactoring, and codemods in source code when rg, grep, sed, or regex would be too brittle because the match depends on syntax, nesting, arguments, imports, function calls, declarations, JSX, or language-aware rewrites.
---

# ast-grep

Use `rg` for literal text and quick inventories. Use `ast-grep` once the query is really about code structure, or when doing refactors and codemods that should match syntax instead of text.

Search first:

```sh
ast-grep --lang <language> --pattern '<pattern>' [paths...]
```

Use `$NAME` metavariables for varying syntax and single-quote patterns so the shell does not expand them:

```sh
ast-grep --lang ts --pattern 'console.log($ARG)'
```

Use `--globs` (plural) to limit files, for example `--globs 'src/**/*.ts'`.

Metavariables bind syntax nodes, not semantic fields; inspect `--json=pretty` before rewriting. On ast-grep 0.43, `import $$$ from $SOURCE` binds `$SOURCE` to the import clause. For module moves, query each shape separately: `import $DECL from "$SOURCE"`, `import type $DECL from "$SOURCE"`, `import "$SOURCE"`, `import("$SOURCE")`, and a concrete re-export such as `export { thing } from "$SOURCE"`.

A bare union may parse as an expression instead of a type. Anchor it in a type context and select the union node; use `ts` or `tsx` for the file:

```sh
ast-grep --lang ts --pattern 'type T = "a" | "b"' --selector union_type [paths...]
```

A literal `\n` in `--rewrite` stays literal. For multiline fixes, pass an actual newline or use a YAML rule with a `fix: |-` block.

Preview rewrites before applying:

```sh
ast-grep --lang <language> --pattern '<pattern>' --rewrite '<replacement>' [paths...]
ast-grep --lang <language> --pattern '<pattern>' --rewrite '<replacement>' --update-all [paths...]
```
