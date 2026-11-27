# Error handling

## Strict mode

Enable strict mode immediately after the shebang. Use the verbose form for
self-documenting scripts; use the compact form in utility scripts.

```bash
#!/usr/bin/env bash
set -o errexit   # exit on any command failure
set -o nounset   # exit on reference to an unbound variable
set -o pipefail  # pipeline fails if any stage fails

# Equivalent compact form
set -euo pipefail
```

`errexit` has one important interaction: commands in `if` conditions, `||`
chains, and `&&` chains are exempt from exit-on-failure. This is intentional
and means conditional logic still works correctly.

```bash
# Fine — 'if' suppresses errexit for the test command
if ! command -v jq &>/dev/null; then
  echo "jq is required" >&2
  exit 1
fi

# Fine — || suppresses errexit for the left side
mkdir -p "${dir}" || { echo "cannot create ${dir}" >&2; exit 1; }
```

## Trap and cleanup

Register a `cleanup` function on `EXIT` so temp files and acquired state are
always released, whether the script exits normally or via an error.

```bash
readonly TMP_DIR
TMP_DIR=$(mktemp -d)

cleanup() {
  rm -rf "${TMP_DIR}"
}
trap cleanup EXIT
```

Register an `ERR` trap to log the failing line number in production scripts:

```bash
on_error() {
  echo "[ERROR] line ${1}: command exited with status ${2}" >&2
}
trap 'on_error ${LINENO} $?' ERR
```

Never reset `trap '' EXIT` inside a subshell to suppress cleanup — it can
prevent the parent's trap from receiving the exit signal.

## Exit codes

Use standard POSIX exit codes for consistency with the shell ecosystem:

| Code  | Meaning                                    |
| ----- | ------------------------------------------ |
| 0     | Success                                    |
| 1     | General error                              |
| 2     | Misuse of a shell built-in or bad argument |
| 126   | Command found but not executable           |
| 127   | Command not found                          |
| 128+N | Terminated by signal N                     |

Define named constants for domain-specific error codes — never use bare
integers in exit calls:

```bash
readonly E_NOT_FOUND=10
readonly E_PERMISSION=11
readonly E_TIMEOUT=12

if [[ ! -f "${config}" ]]; then
  err "config not found: ${config}"
  exit "${E_NOT_FOUND}"
fi
```

## Logging functions

Route all output through timestamped helpers. Define them near the top of
every non-trivial script:

```bash
err() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')] ERROR: $*" >&2
}

warn() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')] WARN: $*" >&2
}

info() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')] INFO: $*"
}
```

## Checking return values

Always check return values for commands that can fail silently:

```bash
# Wrong — cd failure under certain shells is silent even with set -e
cd "${dir}"
rm file

# Right — explicit guard
cd "${dir}" || { err "cannot cd to ${dir}"; exit 1; }
```

Capture `${PIPESTATUS[@]}` when you need individual exit codes from a pipeline
after the fact:

```bash
cat "${file}" | process_data | store_output
pipe_status=("${PIPESTATUS[@]}")
if [[ "${pipe_status[0]}" -ne 0 ]]; then
  err "cat failed"; exit 1
fi
if [[ "${pipe_status[1]}" -ne 0 ]]; then
  err "process_data failed"; exit 1
fi
```

## Intentional error suppression

Document every deliberate suppression with an inline comment:

```bash
# pkill returns 1 when no matching process is found — treat as success
pkill -f myapp || true

# diff returns 1 when files differ — we only care about exit 2 (error)
diff file_a file_b > patch.diff || [[ $? -eq 1 ]]
```
