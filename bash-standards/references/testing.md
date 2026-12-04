# Testing

## ShellCheck

Run ShellCheck on every script before committing. Resolve all warnings. They indicate real bugs, not just style issues.

```bash
shellcheck script.sh
shellcheck -x script.sh              # follow 'source' directives
shellcheck --severity=warning *.sh   # warning and above only
```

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

## CI integration

Add ShellCheck and BATS to every CI pipeline that contains shell scripts.

GitHub Actions example:

```yaml
jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install BATS
        run: |
          git clone https://github.com/bats-core/bats-core.git /tmp/bats
          /tmp/bats/install.sh /usr/local

      - name: Lint
        run: |
          find . -name '*.sh' -not -path '*/vendor/*' \
            -exec shellcheck --severity=warning {} +

      - name: Test
        run: bats tests/
```

## Testing functions in isolation

Design every function to be testable by sourcing the script and calling the function directly. The sourced script must use the `main "$@"` guard (see functions.md) so sourcing does not trigger execution:

```bash
# In a BATS test or interactive shell
source ./deploy.sh       # sources without running main
result=$(parse_config "/path/to/config")
[[ "${result}" == "expected_value" ]]
```
