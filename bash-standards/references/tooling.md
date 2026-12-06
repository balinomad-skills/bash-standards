# Tooling

This file owns tool selection, default tools, common alternatives, installation, pin sources, and CI integration. For test design, see `testing.md`. For runtime utility portability, see `portability.md`. For target Bash version detection, see `version-awareness.md`.

## Project tools first

Use the project's existing tool for each role: formatter, linter, test framework, and hook manager. Do not replace a working tool or install a second tool for the same role. Pin every tool to a reviewed version and use the same pin sources locally and in CI.

If the project has no tool for a role, use the default in the table below. If the existing tool cannot meet the target, for example because it does not support Bash 3.2, state the gap and offer the default as an option.

The table lists default tools; it is not a mandatory stack. The per-tool sections below apply when the project uses that tool. `bash -n` is a builtin pre-flight check, not a replacement for a linter. BATS helper libraries belong to the BATS toolchain. Utility dependencies such as `awk`, `jq`, `curl`, and `sed` are covered in `portability.md`.

## Default tools

`Minimum Bash` is the lowest Bash version the default tool requires to run. `Not applicable` means the tool does not run on Bash. The pin source is the version used by the skill's examples. These are defaults; use the project's existing tool when it has one.

| Tool       | Minimum Bash                     | Pin source                                |
| ---------- | -------------------------------- | ----------------------------------------- |
| ShellCheck | Not applicable (static analyzer) | `koalaman/shellcheck-precommit` `v0.12.0` |
| shfmt      | Not applicable (Go binary)       | `scop/pre-commit-shfmt` `v3.15.0-1`       |
| BATS       | 3.2                              | `bats-core/bats-action` `4.1.0`           |
| pre-commit | Not applicable (Python)          | `pre-commit==4.7.0`                       |

## Common alternatives

The table is illustrative, not exhaustive. Use the project's existing tool when it has one. The default column is the skill's choice for a project with no tool for that role.

| Role            | Default        | Common alternatives                                     | Notes                                                                                  |
| --------------- | -------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Formatter       | shfmt          | The project's formatter                                 | The project's choice takes precedence.                                                 |
| Linter          | ShellCheck     | `checkbashisms`, `shellharden`, `bashate`               | `checkbashisms` for POSIX portability; `shellharden` for quoting; `bashate` for style. |
| Test framework  | BATS           | `shellspec`, `shunit2`                                  | BATS is the default.                                                                   |
| Hook manager    | pre-commit     | `lefthook`, `husky`, `overcommit`                       | The project's choice takes precedence.                                                 |
| Coverage        | none           | `bashcov`, `kcov`                                       | Optional.                                                                              |
| BATS helpers    | none           | `bats-support`, `bats-assert`, `bats-file`, `bats-mock` | Part of the BATS toolchain.                                                            |
| CI system       | GitHub Actions | GitLab CI, CircleCI, Jenkins                            | Use the project's CI system.                                                           |
| Version manager | none           | `asdf`, `mise`                                          | See `version-awareness.md` for target detection.                                       |

## ShellCheck

ShellCheck is the default static analyzer. If the project uses ShellCheck, run it on every script before committing and resolve all warnings; they indicate real bugs, not just style issues. If the project uses another linter, apply the same rule.

```bash
shellcheck script.sh
shellcheck -x script.sh              # follow 'source' directives
shellcheck --severity=warning *.sh   # warning and above only
```

Commit a `.shellcheckrc` at the repository root so local and CI runs use the same shell and source paths:

```ini
shell=bash
external-sources=true
source-path=SCRIPTDIR
```

Set severity on the command line. `.shellcheckrc` does not set `--severity`.

ShellCheck does not parse BATS syntax. Lint the sourced functions in their `.sh` files and exclude `.bats` files from the ShellCheck hook.

When you must suppress a specific check, explain why in the same line:

```bash
# shellcheck disable=SC2086  # intentional splitting of a space-separated list
printf '%s\n' ${list}
```

Never use `# shellcheck disable` as a way to silence warnings you do not understand. If ShellCheck fires on code that looks correct, read the linked wiki page. The bug is almost always real.

```bash
# Bad: suppression with no reason
# shellcheck disable=SC2064
trap "rm -f '${tmp}'" EXIT

# Good: reason on the same line
# shellcheck disable=SC2064  # expand the path now, not at trap time
trap "rm -f '${tmp}'" EXIT
```

## Formatting with shfmt

shfmt is the default formatter. If the project uses shfmt, run it in check mode before committing and keep local and CI settings in `.editorconfig`. If the project uses another formatter, use its check mode and keep the same local and CI settings.

```ini
[*.sh]
indent_style = space
indent_size = 2
case_indent = true
space_redirects = true
language_dialect = bash

[*.bats]
indent_style = space
indent_size = 2
language_dialect = bats
```

```bash
shfmt -d scripts tests
```

`-d` prints a diff and exits non-zero when a file needs formatting. Use `-w` to write changes. `.editorconfig` selects the Bash dialect for `.sh` files and the BATS dialect for `.bats` files. Use `-ln bats` only when a BATS file does not use the `.bats` extension.

Match the project's existing indentation. Set `indent_style = tab` or `indent_size = 4` when the project already uses them.

## BATS

BATS is the default test framework. If the project uses BATS, install it through the project's package manager or the `bats-core/bats-action` pin. Pin the version and record it in CI logs. If the project uses another framework, apply the same test design rules with that framework.

For test design, fixtures, helper usage, and test execution, see `testing.md`.

Install the helper libraries through the project's package manager, or vendor them under `test/test_helper` when the project does not use a package manager. Set `BATS_LIB_PATH` to the directory that contains the installed libraries when the project uses `bats_load_library`. The helper libraries are `bats-support`, `bats-assert`, `bats-file`, and `bats-mock`. See `testing.md` for `bats_load_library` and `load` usage.

## Pre-commit

pre-commit is the default hook manager. If the project uses pre-commit, run the same lint and formatting checks locally that CI runs and pin every hook to a reviewed revision. If the project uses another hook manager, apply the same rule.

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: check-added-large-files
      - id: end-of-file-fixer
      - id: trailing-whitespace
  - repo: https://github.com/koalaman/shellcheck-precommit
    rev: v0.12.0
    hooks:
      - id: shellcheck
        args: ["--severity=warning", "-x"]
        exclude: '\.bats$'
  - repo: https://github.com/scop/pre-commit-shfmt
    rev: v3.15.0-1
    hooks:
      - id: shfmt
        args: ["-d", "-i", "2", "-ci"]
        exclude: '\.bats$'
```

```bash
pre-commit install
pre-commit run --all-files
```

Pin each `rev` to a reviewed version tag. Run `pre-commit autoupdate` deliberately and review the diff. Run `shfmt -d tests` separately for `.bats` files.

Adjust `-i` and the `.editorconfig` together when the project uses tabs or four spaces. The official ShellCheck hook runs in Docker. If Docker is unavailable, run ShellCheck directly.

## CI integration

Run the project's linter, formatter, and test framework in every CI pipeline that contains shell scripts. Use a version matrix that includes the confirmed minimum Bash and the newest supported Bash. The example uses ShellCheck, shfmt, BATS, and pre-commit. Replace the example versions with the project's confirmed values:

GitHub Actions example:

```yaml
name: CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  shell:
    name: Bash ${{ matrix.bash }}
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        include:
          - os: ubuntu-latest
            bash: "5.x"
          - os: macos-latest
            bash: "3.2"
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1

      - name: Setup BATS
        id: setup-bats
        uses: bats-core/bats-action@3566550e0f594451ac0f58fcbfdeca93aa29a45e  # 4.1.0

      - name: Record Bash version
        run: /bin/bash --version

      - name: Pre-commit
        if: runner.os == 'Linux'
        run: |
          python -m pip install pre-commit==4.7.0
          pre-commit run --all-files

      - name: Test
        env:
          BATS_LIB_PATH: ${{ steps.setup-bats.outputs.lib-path }}
        run: /bin/bash "$(command -v bats)" tests/
```

Pin every action to a full commit SHA and record the release in a comment. Never use a mutable tag such as `@v4`.

Set `permissions: contents: read` at workflow level. Grant `contents: write` only to a job that publishes a release.

Run the pre-commit step only on Linux when the ShellCheck hook uses Docker. Run the BATS suite on every Bash version in the matrix. Add a container job for each intermediate version that the feature matrix requires. For the full portability test matrix and its rationale, see `portability.md`.

## Tool acquisition

Install the project's chosen tool through the project's package manager or the pin source in the default tools table. Do not install a second tool for a role that the project already fills.

Pin the version in the project's lockfile, pre-commit `rev`, or CI action SHA. Run the tool's version command and record the result in CI logs. Update the local and CI pin sources together.

For Bash itself, see `version-awareness.md`. For runtime utilities, see `portability.md`.

## See also

- `testing.md` for test design, BATS examples, fixtures, and test isolation.
- `portability.md` for runtime utility portability and the Bash feature matrix.
- `version-awareness.md` for target Bash version detection and modes.
