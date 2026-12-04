# Testing

## ShellCheck

Run ShellCheck on every script before committing. Resolve all warnings. They indicate real bugs, not just style issues.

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

Run `shfmt` in check mode before committing. Keep local and CI settings in `.editorconfig`:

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

## Syntax check

Run `bash -n` as a pre-flight check before you execute a script in CI:

```bash
bash -n script.sh && echo "syntax OK"
```

`bash -n` parses without executing. It catches syntax errors but not runtime errors, so use it together with ShellCheck.

## Unit testing with BATS

Use [BATS (Bash Automated Testing System)](https://github.com/bats-core/bats-core) for unit-style tests of individual functions. Structure tests to mirror the source tree:

```text
project/
├── scripts/
│   ├── deploy.sh
│   └── lib/
│       └── utils.sh
└── tests/
    ├── deploy.bats
    └── utils.bats
```

Example test file:

```bash
#!/usr/bin/env bats

setup() {
  # Source the library; 'main "$@"' guard prevents execution
  source "${BATS_TEST_DIRNAME}/../scripts/lib/utils.sh"
}

@test "is_installed returns 0 for bash" {
  run is_installed bash
  [[ "$status" -eq 0 ]]
}

@test "is_installed returns 1 for a nonexistent binary" {
  run is_installed __nonexistent_command_xyz__
  [[ "$status" -ne 0 ]]
}

@test "parse_port rejects non-numeric input" {
  run parse_port "abc"
  [[ "$status" -ne 0 ]]
  [[ "${output}" == *"must be a positive integer"* ]]
}

@test "parse_port accepts a valid port" {
  run parse_port "8080"
  [[ "$status" -eq 0 ]]
}
```

Run tests:

```bash
bats tests/
bats tests/ --tap          # TAP output for CI
```

### File and test fixtures

Use `setup_file` and `teardown_file` for state shared by every test in a file. Use `BATS_TEST_TMPDIR` for per-test output and `BATS_FILE_TMPDIR` for shared fixtures:

```bash
#!/usr/bin/env bats

setup_file() {
  export SHARED_FIXTURE="${BATS_FILE_TMPDIR}/fixture"
  mkdir -p "${SHARED_FIXTURE}"
  printf '%s\n' input > "${SHARED_FIXTURE}/input.txt"
}

teardown_file() {
  if [[ -n "${SHARED_FIXTURE:-}" ]]; then
    rm -rf -- "${SHARED_FIXTURE}"
  fi
}

@test "reads the shared fixture" {
  run cat "${SHARED_FIXTURE}/input.txt"
  [[ "${status}" -eq 0 ]]
  [[ "${output}" == "input" ]]
}
```

`setup_file` runs once before the first test in the file. `teardown_file` runs once after the last test. `BATS_TEST_TMPDIR` is a fresh directory for each test.

### Helper libraries

Load `bats-support`, `bats-assert`, and `bats-file` in `setup`. Use `bats_load_library` when the helpers are installed through `BATS_LIB_PATH`, or `load` when they are vendored under `test/test_helper`:

```bash
setup() {
  bats_load_library bats-support
  bats_load_library bats-assert
  bats_load_library bats-file
}

@test "creates the output file" {
  run touch "${BATS_TEST_TMPDIR}/output.txt"
  assert_success
  assert_file_exists "${BATS_TEST_TMPDIR}/output.txt"
}
```

Use `assert_success`, `assert_failure`, `assert_output`, and `assert_file_exists` instead of hand-written status checks when the helper is available.

## Dry-run pattern

Add a `--dry-run` flag (and respect a `DRY_RUN` environment variable) in any script that makes destructive or irreversible changes. Route all side-effecting commands through a `run_cmd` wrapper:

```bash
DRY_RUN="${DRY_RUN:-false}"

run_cmd() {
  if [[ "${DRY_RUN}" == "true" ]]; then
    echo "[DRY-RUN] $*" >&2
  else
    "$@"
  fi
}

# Usage: the wrapper handles both modes transparently
run_cmd rm -rf "${target_dir}"
run_cmd aws s3 cp "${src}" "s3://${BUCKET}/${key}"
```

Parse the flag in `parse_args`:

```bash
parse_args() {
  while (($#)); do
    case "$1" in
      --dry-run) DRY_RUN=true; shift ;;
      --) shift; break ;;
      -?*) err "unknown option: $1"; exit 64 ;;
      *) break ;;
    esac
  done
}
```

## Debug mode

Support a `DEBUG` environment variable that activates `set -x` tracing without modifying the script:

```bash
#!/usr/bin/env bash
set -euo pipefail

[[ "${DEBUG:-}" == "true" ]] && set -x
```

Invocation:

```bash
DEBUG=true ./script.sh arg1 arg2
```

`set -x` prints commands and their expanded arguments. Never enable `DEBUG` when any of these contain secrets: arguments, environment variables, or files. Keep `DEBUG` off in production.

To trace only a specific section:

```bash
set -x
risky_operation
set +x
```

## Pre-commit

Run the same lint and formatting checks locally that CI runs. Pin every hook to a reviewed revision:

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

Run ShellCheck, `shfmt`, and BATS in every CI pipeline that contains shell scripts. Use a version matrix that includes the confirmed minimum Bash and the newest supported Bash. Replace the example versions with the project's confirmed values:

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

Run the pre-commit step only on Linux when the ShellCheck hook uses Docker. Run the BATS suite on every Bash version in the matrix. Add a container job for each intermediate version that the feature matrix requires.

## Testing functions in isolation

Design every function to be testable by sourcing the script and calling the function directly. The sourced script must use the `main "$@"` guard (see functions.md) so sourcing does not trigger execution:

```bash
# In a BATS test or interactive shell
source ./deploy.sh       # sources without running main
result=$(parse_config "/path/to/config")
[[ "${result}" == "expected_value" ]]
```
