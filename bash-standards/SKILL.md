---
name: bash-standards
description: |
    Triggers on all Bash scripting tasks: writing, reviewing, debugging, and improving Bash scripts, including BATS tests. Provides Bash coding standards for correctness, portability, hardening, trap and exit handling, process control, option parsing, and test practices. Also triggers when Bash scripts, .sh files with a Bash shebang, or .bats files are present, or when the user mentions bash, Bash shebang, shellcheck, set -e, pipefail, Bash trap, Bash signal handling, flock in a Bash script, Bash timeout, getopts, BATS, or asks to automate tasks with a Bash shell script. Keywords: bash, Bash script, Bash shell script, .sh, .bats, shellcheck, Bash CI script, bash function, bash array, Bash exit code, Bash command substitution. Does not apply to POSIX sh, zsh, fish, or PowerShell scripts, general Linux command-line questions with no scripting component, or tasks where Bash appears only incidentally inside Go, Python, PHP, or other non-Bash work.
license: MIT
metadata:
    version: 1.2.0
    updated: "2026-12-19"
    bash_reviewed: 5.3.20
---

# Bash Standards

## Scope

This skill covers Bash source code only. For Markdown documentation alongside scripts, follow the conventions of the repository or project where the script is used. For architecture decisions that span multiple languages, apply this skill only to the Bash components.

Coverage baseline: Bash 3.2 through Bash 5.3.20, reviewed on 2026-12-05.

## Behavior (always applies)

- `Always` and `Never` are mandatory. `Prefer` is a recommendation. Declarative rules are requirements. Do not use `should` to state a requirement.
- Skip shell basics unless asked.
- If you can answer a request correctly without clarification, answer it. Ask only when the missing information affects correctness, behavior, or API design. When you must ask:
    1. State the blocking question(s) explicitly.
    2. Explain briefly why it matters and what it affects.
    3. List options with trade-offs and a recommended default.

Wait for confirmation before applying any assumption-driven change.

## Initialization Protocol (Delegated)

The version-awareness protocol is strictly delegated to `references/version-awareness.md`. Immediately read and follow that file in its entirety to establish the target Bash version and the strict or non-strict mode.

## Reference files: load based on task

| Primary task                                                 | Read                                                                                                                                                                       |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Writing a new script from scratch                            | `references/error-handling.md` + `references/naming.md` + `references/formatting.md` + `references/functions.md` + `references/arguments.md` + `references/portability.md` |
| Reviewing, debugging, fixing, or changing an existing script | `references/pitfalls.md` + `references/error-handling.md` + `references/testing.md`                                                                                        |
| Fallback: any other Bash task                                | the reference files relevant to the task                                                                                                                                   |

Choose one primary row. Use the fallback only when no primary row applies.

| Topic                                                 | Add                                                                         |
| ----------------------------------------------------- | --------------------------------------------------------------------------- |
| Security audit or hardening                           | `references/security.md` + `references/pitfalls.md` (if not already loaded) |
| Argument parsing, options, or usage text              | `references/arguments.md`                                                   |
| Error handling, traps, process control, or exit codes | `references/error-handling.md`                                              |
| Testing and test design                               | `references/testing.md`                                                     |
| Tool selection, linting, CI integration               | `references/tooling.md`                                                     |
| Naming, style, or code formatting                     | `references/naming.md` + `references/formatting.md`                         |
| Bash feature matrix or GNU/BSD utility differences    | `references/portability.md`                                                 |
| Session-start target version and mode                 | `references/version-awareness.md`                                           |

Add every topic row that the task explicitly covers. Do not add a topic row that the task does not cover.

Load only what the task requires. Never pre-load all files. Do not load a file twice.

## Rules that always apply

- Every executable Bash script starts with `#!/usr/bin/env bash`.
- Enable strict mode immediately after the shebang with `set -euo pipefail`.
- BATS test files start with `#!/usr/bin/env bats` and follow BATS conventions; do not add `set -euo pipefail` to them.
- Sourced libraries carry no shebang and do not enable strict mode; the calling script owns strict mode.
- All error messages go to STDERR. Normal output goes to STDOUT.
- Use `if` by default for control flow. Use `||` for a single failure guard that reports and exits or returns. Use `||` for intentional handling of legitimate non-zero exits. Use `&&` only for a single success-only action when failure of the test is not an error. Do not use `&&` as the last command of a function or script. Never use `A && B || C` as if-then-else.
- Never produce code that fails ShellCheck at warning level or above for the project's pinned ShellCheck version. If the project has no pin, use the default in `references/tooling.md`.
- Prefer alternatives to `eval`. Never pass external or unvalidated input to `eval`. Use arrays, `printf -v`, `${!name}`, `local -n` on Bash 4.3 and later, or `case` dispatch.
- Never hardcode secrets, passwords, or tokens in a script.
