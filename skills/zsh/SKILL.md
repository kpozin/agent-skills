---
name: zsh
description: Use before writing shell commands when the shell is zsh (for example, macOS), especially commands that loop over or pass a list stored in a variable, use glob characters in flags, or put `:` or `=` next to a variable or word.
---

# zsh

zsh is not bash. These differences break bash-style commands, often silently.

- **Unquoted variables are not word-split.** `F="a.ts b.ts"; cmd $F` passes one argument, and `for f in $F` runs once. Use an array: `F=(a.ts b.ts)`, or `F=(${(f)"$(git ls-files '*.ts')"})` for one item per line. Use `${=F}` to split a string on whitespace. You can also pipe into `xargs`, or run `bash -c '...'`.
- **A glob that matches nothing is an error.** `grep --include=*.ts` fails with `no matches found`, and the command does not run. Quote every glob meant for the program: `--include='*.ts'`, `find . -name '*.md'`.
- **`$var:` can start a modifier.** In `git show "$B:apps/x"`, zsh reads `:a` as a modifier and passes `/current/dir/HEADpps/x`. Write `"${B}:apps/x"`.
- **A word that starts with `=` is a command lookup.** `echo ====` fails with `=== not found`. Quote it: `echo '===='`.
