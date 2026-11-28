---
name: bash-standards
description: |
    Triggers on all Bash scripting tasks: writing, reviewing, debugging, and improving shell scripts. Also triggers when .sh files are present, or when the user mentions bash, shell script, shebang, shellcheck, set -euo pipefail, trap, getopts, or asks to automate tasks with a shell. Keywords: bash, shell script, .sh, shell automation, shellcheck, CI script, DevOps bash, bash function, bash array, bash error handling. Does not apply to sh/zsh/fish/PowerShell scripts, general Linux command-line questions with no scripting component, or tasks where Go, Python, or another language skill is already active for the same file.
license: MIT
metadata:
    version: 1.0.0
    updated: 2026-11-27
    tags: [code, bash]
---

# Bash Standards

## Scope

This skill covers Bash source code only. For Markdown documentation alongside scripts, follow the conventions of the repository or project where the script is used. For architecture decisions that span multiple languages, apply this skill only to the Bash components.

## Behaviour (always applies)

- Skip shell basics unless asked.
- Determine the minimum Bash version before producing code. Use `BASH_VERSION`, the CI matrix, the container base image, project documentation, or an explicit user statement as a signal. Treat `BASH_VERSION` as the running shell only, not the target.
- If no target is detected, ask: "No Bash version detected. What is the minimum target version?" If the user asks for guidance, list versions with trade-offs. Do not assume a default. Announce the confirmed version before producing code.
- If you can answer a request correctly without clarification, answer it. Ask only when the missing information affects correctness, behaviour, or API design. When you must ask:
    1. State the blocking question(s) explicitly.
    2. Explain briefly why it matters and what it affects.
    3. List options with trade-offs and a recommended default.

Wait for confirmation before applying any assumption-driven change.

## Reference files: load based on task

| Task                                          | Read                                                                                                                                           |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Writing a new script from scratch             | `references/error-handling.md` + `references/naming.md` + `references/formatting.md` + `references/functions.md` + `references/portability.md` |
| Code review that fits no single row           | the reference files relevant to the code under review                                                                                          |
| Security audit or hardening a script          | `references/security.md` + `references/pitfalls.md`                                                                                            |
| Error handling, traps, or exit codes only     | `references/error-handling.md`                                                                                                                 |
| Testing, CI integration, or linting           | `references/testing.md`                                                                                                                        |
| Naming, style, or formatting question only    | `references/naming.md` + `references/formatting.md`                                                                                            |
| Bash version or GNU/BSD utility question only | `references/portability.md`                                                                                                                    |
| Debugging or fixing a broken script           | `references/pitfalls.md` + `references/error-handling.md` + `references/testing.md`                                                            |
| General bash question (no code provided)      | `references/formatting.md` only                                                                                                                |

Specific rows take precedence over the debugging row. Use the debugging row only when no specific row applies.

Load only what the task requires. Never pre-load all files.

## Rules that always apply

- Every script starts with `#!/usr/bin/env bash`.
- Enable strict mode immediately after the shebang with `set -euo pipefail`.
- All error messages go to STDERR. Normal output goes to STDOUT.
- Never produce code that fails ShellCheck at warning level or above.
- Never use `eval`.
- Never hardcode secrets, passwords, or tokens in a script.
