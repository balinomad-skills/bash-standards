# Testing

For tool selection, installation, pin sources, and CI integration, see `tooling.md`. For runtime utility portability, see `portability.md`.

## Syntax check

Run `bash -n` as a pre-flight check before you execute a script in CI:

```bash
if bash -n script.sh; then
  echo "syntax OK"
else
  exit 1
fi
```

`bash -n` parses without executing. It catches syntax errors but not runtime errors, so use it together with the project's linter.

## Unit testing with BATS

If the project uses [BATS (Bash Automated Testing System)](https://github.com/bats-core/bats-core), use it for unit-style tests of individual functions, and structure the test suite to mirror the source tree. If the project uses another framework, apply the same test design rules with that framework. For BATS installation and pin sources, see `tooling.md`.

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

Use `setup_file` and `teardown_file` for state shared by every test in a file. Use `BATS_TEST_TMPDIR` for per-test output and `BATS_FILE_TMPDIR` for shared fixtures (Bats 1.4.0 or later):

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

`setup_file` runs once before the first test in the file. `teardown_file` runs once after the last test. `BATS_TEST_TMPDIR` is a fresh directory for each test. `BATS_TEST_TMPDIR` and `BATS_FILE_TMPDIR` require Bats 1.4.0 or later. On older Bats, use `BATS_TMPDIR` or `mktemp` and clean up in `teardown`.

### Helper libraries

Load `bats-support`, `bats-assert`, and `bats-file` in `setup`. Use `bats_load_library` (Bats 1.6.0 or later) when `BATS_LIB_PATH` contains the helpers; see `tooling.md` for installation. Use `load` when the helpers are vendored under `test/test_helper`. `load` resolves relative to the test file, so the vendored path must be relative to the test file, for example `../test/test_helper/...` when tests live in `tests/`:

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

On older Bats, replace these calls with `load` and relative or absolute paths.

Use `assert_success`, `assert_failure`, `assert_output`, and `assert_file_exists` instead of hand-written status checks when the helper is available.

## Dry-run pattern

Add a `--dry-run` flag to any script that makes destructive or irreversible changes. Respect a `DRY_RUN` environment variable in the same script. Route all side-effecting commands through a `run_cmd` wrapper:

```bash
DRY_RUN="${DRY_RUN:-false}"

run_cmd() {
  if [[ "${DRY_RUN}" == "true" ]]; then
    printf '[DRY-RUN] %s\n' "$*" >&2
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
      -?*) err "unknown option: $1"; exit 2 ;;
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

if [[ "${DEBUG:-}" == "true" ]]; then
  set -x
fi
```

Invocation:

```bash
DEBUG=true ./script.sh arg1 arg2
```

`set -x` prints commands and their expanded arguments. Never enable `DEBUG` when any of these contain secrets: arguments, environment variables, or files. Keep `DEBUG` off in production. See `security.md` for the full process-exposure and xtrace rules.

To trace only a specific section:

```bash
set -x
risky_operation
set +x
```

## Testing functions in isolation

Design every function to be testable by sourcing the script and calling the function directly. The sourced script must use the `main "$@"` guard (see functions.md) so sourcing does not trigger execution:

```bash
# In a BATS test or interactive shell
result=$(
  source ./deploy.sh       # sources without running main
  parse_config "/path/to/config"
)
[[ "${result}" == "expected_value" ]]
```

The command substitution runs the sourced script in a subshell. Options set by the sourced script do not affect the test shell.
