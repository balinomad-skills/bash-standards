# Error handling

## Strict mode

Enable strict mode immediately after the shebang with `set -euo pipefail`.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Equivalent verbose form
set -o errexit   # exit on any command failure
set -o nounset   # exit on reference to an unbound variable
set -o pipefail  # pipeline fails if any stage fails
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
TMP_DIR=$(mktemp -d)
readonly TMP_DIR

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

Each shell, including a subshell, has its own trap table. Setting
`trap '' EXIT` in a subshell affects only that subshell's current `EXIT` trap;
the parent's trap still runs.

Never use `trap '' EXIT` in a subshell expecting it to suppress the parent's
cleanup. It can only skip the subshell's own cleanup.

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

Always check return values for commands that can fail silently. A plain `cd`
failure aborts under `set -e`. It is ignored only in an `errexit`-suppressed
context: an `if`, `elif`, `while`, or `until` condition; the left side of an
AND list or an OR list; a non-final pipeline stage; a command prefixed with
`!`; or a function called from any of these.

```bash
# Wrong — a plain cd failure aborts without a clear diagnostic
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
