---
name: bash-standards
description: |
    Triggers on all Bash scripting tasks: writing, reviewing, debugging, and improving shell scripts. Provides Bash coding standards for correctness, portability, security, error handling, process control, argument parsing, and testing. Also triggers when .sh files are present, or when the user mentions bash, shell script, shebang, shellcheck, set -euo pipefail, trap, signal, lock, timeout, getopts, or asks to automate tasks with a shell. Keywords: bash, shell script, .sh, shell automation, shellcheck, CI script, DevOps bash, bash function, bash array, bash error handling, bash process control. Does not apply to sh/zsh/fish/PowerShell scripts, general Linux command-line questions with no scripting component, or tasks where Go, Python, or another language skill is already active for the same file.
license: MIT
metadata:
    version: 1.0.0
    updated: 2026-12-04
---

# Bash Standards

## Scope

This skill covers Bash source code only. For Markdown documentation alongside scripts, follow the conventions of the repository or project where the script is used. For architecture decisions that span multiple languages, apply this skill only to the Bash components.

## Behaviour (always applies)

- Skip shell basics unless asked.
- Determine the minimum Bash version before producing code. Use the CI matrix, the container base image, project documentation, or an explicit user statement as a signal. Use `BASH_VERSION` only to identify the running shell. Confirm the target separately.
- If no target is detected, ask: "No Bash version detected. What is the minimum target version?" If the user asks for guidance, list versions with trade-offs. Do not assume a default. Announce the confirmed version before producing code.
- If you can answer a request correctly without clarification, answer it. Ask only when the missing information affects correctness, behaviour, or API design. When you must ask:
    1. State the blocking question(s) explicitly.
    2. Explain briefly why it matters and what it affects.
    3. List options with trade-offs and a recommended default.

Wait for confirmation before applying any assumption-driven change.

## Reference files: load based on task

| Primary task                                                 | Read                                                                                                                                                                       |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Writing a new script from scratch                            | `references/error-handling.md` + `references/naming.md` + `references/formatting.md` + `references/functions.md` + `references/arguments.md` + `references/portability.md` |
| Reviewing, debugging, fixing, or changing an existing script | `references/pitfalls.md` + `references/error-handling.md` + `references/testing.md`                                                                                        |
| General Bash question with no code                           | `references/formatting.md` only                                                                                                                                            |
| Fallback: any other Bash task with code                      | the reference files relevant to the task                                                                                                                                   |

Choose one primary row. Use the fallback only when no primary row applies.

| Topic                                                 | Add                                                                         |
| ----------------------------------------------------- | --------------------------------------------------------------------------- |
| Security audit or hardening                           | `references/security.md` + `references/pitfalls.md` (if not already loaded) |
| Argument parsing, options, or usage text              | `references/arguments.md`                                                   |
| Error handling, traps, process control, or exit codes | `references/error-handling.md`                                              |
| Testing, CI integration, or linting                   | `references/testing.md`                                                     |
| Naming, style, or formatting                          | `references/naming.md` + `references/formatting.md`                         |
| Bash version or GNU/BSD utility differences           | `references/portability.md`                                                 |

Add every topic row that the task explicitly covers. Do not add a topic row that the task does not cover.

Load only what the task requires. Never pre-load all files. Do not load a file twice.

## Rules that always apply

- Every script starts with `#!/usr/bin/env bash`.
- Enable strict mode immediately after the shebang with `set -euo pipefail`.
- All error messages go to STDERR. Normal output goes to STDOUT.
- Never produce code that fails ShellCheck at warning level or above.
- Prefer alternatives to `eval`. Never pass external or unvalidated input to `eval`. Use arrays, `printf -v`, `${!name}`, `local -n` on Bash 4.3 and later, or `case` dispatch.
- Never hardcode secrets, passwords, or tokens in a script.
