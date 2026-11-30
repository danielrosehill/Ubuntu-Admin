---
name: shell-aliases
description: Moved. Bash aliases and z (zoxide) aliases now live in the shell-aliases plugin; use its bash-aliases or z-aliases skill.
---

# Moved to the `shell-aliases` plugin

This skill moved on 2026-11-30 to the dedicated **`shell-aliases`** plugin
(https://github.com/danielrosehill/Shell-Aliases-Plugin):

| Need | Skill |
|---|---|
| Add, edit, list, search, prune or back up aliases in `~/.bash_aliases` | `shell-aliases:bash-aliases` |
| A word that jumps to a directory with `z` (zoxide, via zalias) | `shell-aliases:z-aliases` |
| Install or update zoxide and zalias | `shell-aliases:setup` |

Install: `claude plugins install shell-aliases@danielrosehill`. Load and follow the matching skill
there instead of improvising from this stub.
