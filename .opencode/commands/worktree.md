---
description: Create a worktree under .worktree/
---

Use $ARGUMENTS as the proposed worktree name.

Remove spaces at the start and end. Convert uppercase letters to lowercase. Replace each group of spaces with one hyphen.

The final name must match `[a-z0-9]+(-[a-z0-9]+)*`. If it does not match, run no command. Report the invalid name.

Run only `git worktree add .worktree/<name>` from the current directory. Do not change directory or create a commit. Report the command output, including any error.
