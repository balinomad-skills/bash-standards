# Error handling and process control

## Strict mode

The code below uses the strict-mode baseline from `SKILL.md`.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Equivalent verbose form
set -o errexit   # exit on any command failure
set -o nounset   # exit on reference to an unbound variable
set -o pipefail  # pipeline fails if any stage fails
```

`-E` (`errtrace`) is not part of the baseline. Enable it when the script installs an `ERR` trap so the trap is inherited by functions, command substitutions, and subshells. `-E` inherits the `ERR` trap, not `errexit`.

Use `shopt -s inherit_errexit` on Bash 4.4 and later when `set -e` must apply inside command substitutions:

```bash
shopt -s inherit_errexit
```

`errexit` does not exit when a command fails in one of these conditions:

- `if`
- `elif`
- `while`
- `until`

It also does not exit for a failing command in an `&&` or `||` list. In a list that is not itself a condition, the command after the final `&&` or `||` does not receive the list exemption from `errexit`.

```bash
# Fine: 'if' suppresses errexit for the test command
if ! command -v jq &>/dev/null; then
  echo "jq is required" >&2
  exit 1
fi

# Fine: || suppresses errexit for the left side
mkdir -p "${dir}" || { echo "cannot create ${dir}" >&2; exit 1; }
```

## Trap and cleanup

Register a `cleanup` function on `EXIT` to release temp files and acquired state whether the script exits normally or with an error. Make `cleanup` safe to run more than once because a signal handler and the `EXIT` trap can both call it:

```bash
TMP_DIR=$(mktemp -d)
readonly TMP_DIR
TMP_FILES=()
LOCK_DIR=
cleanup_done=0

cleanup() {
  if (( cleanup_done )); then
    return 0
  fi
  if (( ${#TMP_FILES[@]} )); then
    rm -f -- "${TMP_FILES[@]}" || return 1
  fi
  if [[ -n ${LOCK_DIR} ]]; then
    rm -rf -- "${LOCK_DIR}" || return 1
  fi
  if rm -rf -- "${TMP_DIR}"; then
    cleanup_done=1
  else
    return 1
  fi
}

on_exit() {
  local status=$?
  if ! cleanup; then
    echo "cleanup failed" >&2
    if (( status == 0 )); then
      status=1
    fi
  fi
  exit "${status}"
}

trap on_exit EXIT
```

Capture the exit status before cleanup. Preserve a non-zero status. If cleanup fails after a successful run, exit 1. Add temporary files to `TMP_FILES` and set `LOCK_DIR` after acquiring a lock so cleanup removes them.

Register an `ERR` trap to log the failing line number in production scripts. Enable `-E` so the trap is inherited by functions, command substitutions, and subshells:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

on_error() {
  echo "[ERROR] line ${1}: command exited with status ${2}" >&2
}
trap 'on_error ${LINENO} $?' ERR
```

Each shell, including a subshell, has its own trap table. Setting `trap '' EXIT` in a subshell affects only that subshell's current `EXIT` trap. The parent's trap still runs.

Never use `trap '' EXIT` in a subshell to suppress the parent's cleanup. The command changes only the subshell's `EXIT` disposition. The parent's `EXIT` trap still runs when the parent exits.

```bash
# Wrong: this does not suppress the parent's cleanup.
(
  trap '' EXIT
  exit 1
)

# Right: let the parent's EXIT trap run.
(
  exit 1
)
```

## Signals

Trap `INT`, `TERM`, and `HUP` when the script creates temporary state or starts child processes. In the handler:

1. Remove the trap.
2. Forward the signal when needed.
3. Escalate to `TERM`, then `KILL`.
4. Reap the child.
5. Run cleanup.
6. Re-raise the signal so the caller observes the signal exit status.

```bash
child_pid=
forward_signals=1

on_signal() {
  local signal=$1
  trap - "${signal}"
  if [[ -n ${child_pid} ]]; then
    if (( forward_signals )); then
      kill -s "${signal}" "${child_pid}" 2>/dev/null || true
    fi
    (
      exec 9>&- 2>/dev/null || true
      sleep 5
      kill -TERM "${child_pid}" 2>/dev/null || true
      sleep 5
      kill -KILL "${child_pid}" 2>/dev/null || true
    ) &
    local watchdog=$!
    wait "${child_pid}" 2>/dev/null || true
    kill "${watchdog}" 2>/dev/null || true
    wait "${watchdog}" 2>/dev/null || true
  fi
  cleanup || true
  kill -s "${signal}" "$$"
}

trap 'on_signal INT' INT
trap 'on_signal TERM' TERM
trap 'on_signal HUP' HUP
```

- Set `forward_signals=0` when the child receives the terminal signal directly.
- Start the child in its own process group where `setsid` is available, then signal the group only when the child leads it:

```bash
setsid bash -c 'echo $$ >"$1"; exec run_child' _ "${pidfile}" &
for _ in 1 2 3 4 5; do
  [[ -s "${pidfile}" ]] && break
  sleep 1
done
if [[ ! -s "${pidfile}" ]]; then
  err "child did not start"
  exit 1
fi
child_pid=$(< "${pidfile}")
kill -TERM -- "-${child_pid}"
```

`setsid` execs an external program; `run_child` must be an external command, not a shell function.

Under job control (`set -m` or an interactive shell), the shell places a background job in its own process group. `setsid` then sees that it is already a process-group leader and forks. The `setsid` parent exits. `$!` is the `setsid` parent PID, not the session-leader PID. The group kill targets the process group led by the dead `setsid` parent. `wait` targets the dead `setsid` parent. The real child continues to run.

Use one of two fixes:

- Disable job control before starting the child (`set +m`). Then `$!` is the session-leader PID.
- Capture the child PID inside the new session. Write `$$` to a pidfile before `exec run_child`.

Do not use `$!` as the session-leader PID while job control is enabled.

- Send `TERM` before `KILL`. The handler sends `TERM` after 5 seconds and `KILL` after 10 seconds.
- Wait for the child after signaling it. The handler reaps the child before cleanup.

## Locking and concurrency

Use `flock` on an open file descriptor for a host-local lock. Create the lock file in an application-owned directory with mode `0700`:

```bash
APP_STATE_DIR="${XDG_STATE_HOME:-${HOME:?HOME is not set}/.local/state}/myapp"
mkdir -p -- "${APP_STATE_DIR}"
chmod 0700 "${APP_STATE_DIR}"
LOCK_FILE="${APP_STATE_DIR}/lock"

exec 9>"${LOCK_FILE}"
flock -n 9 || { echo "another instance is running" >&2; exit 1; }
```

The lock releases when the last process holding file descriptor 9 closes it. Close file descriptor 9 in child processes that do not need the lock:

```bash
(
  exec 9>&- 2>/dev/null || true
  run_child
)
```

Do not delete the lock file while another process may hold it:

```bash
# Wrong: this can delete a lock that another process is using.
rm -f "${LOCK_FILE}"
```

Use a `mkdir` lock when `flock` is unavailable. Keep it in the same private per-user directory:

```bash
LOCK_DIR=

acquire_lock() {
  local dir="${APP_STATE_DIR}/lock.dir"
  if mkdir "${dir}" 2>/dev/null; then
    LOCK_DIR="${dir}"
    if ! printf '%s\n' "$$" > "${LOCK_DIR}/pid"; then
      rm -rf -- "${LOCK_DIR}"
      LOCK_DIR=
      return 1
    fi
    return 0
  fi
  local owner
  owner=$(< "${dir}/pid") || {
    echo "lock exists without a PID file: ${dir}" >&2
    return 1
  }
  [[ ${owner} =~ ^[1-9][0-9]*$ ]] || {
    echo "lock has an invalid PID: ${dir}" >&2
    return 1
  }
  if kill -0 "${owner}" 2>/dev/null; then
    return 1
  fi
  echo "stale lock owned by PID ${owner}: remove ${dir} manually" >&2
  return 1
}
```

The `mkdir` lock needs a stale-lock policy. Do not remove a lock automatically; a delayed process can delete a lock that was just acquired by another process. Validate the PID, report a stale lock, and require manual removal. The `kill -0` check can be fooled by PID reuse; include a start time or boot ID when that risk matters. Set `LOCK_DIR` only after `mkdir` succeeds, and register `LOCK_DIR` for removal in `cleanup` so a normal exit releases the lock. In `kill`, PID 0 means the caller's process group, so `kill -0 0` succeeds. The owner pattern excludes 0.

- Make retried operations idempotent. Use `mkdir -p` and replace complete outputs instead of appending to them:

```bash
mkdir -p -- "${OUT_DIR}"
mv -- "${tmp}" "${OUT_DIR}/result.json"
```

- On Bash 4.3 and later, `wait -n` returns when any child exits:

```bash
status=0
if (( BASH_VERSINFO[0] > 4 )) ||
   (( BASH_VERSINFO[0] == 4 && BASH_VERSINFO[1] >= 3 )); then
  wait -n || status=$?
fi
```

- On Bash 3.2, wait for all children or poll `jobs -pr`.
- Preserve a non-zero status from any child. Do not discard a non-zero status from `wait`.
- Use `xargs -0 -P` only when the target `xargs` supports both options and the jobs share no mutable state and have no ordering requirement:

```bash
if (( ${#jobs[@]} )); then
  printf '%s\0' "${jobs[@]}" | xargs -0 -n 1 -P "${MAX_JOBS}" process_job
fi
```

`xargs` requires an external command; `process_job` must be an external command, not a shell function.

**Portable fallback for Bash 3.2:**

```bash
pids=()
if (( ${#jobs[@]} )); then
  for job in "${jobs[@]}"; do
    run_job "${job}" &
    pids+=("$!")
  done
fi

status=0
if (( ${#pids[@]} )); then
  for pid in "${pids[@]}"; do
    wait "${pid}" || status=$?
  done
fi
exit "${status}"
```

## Atomic writes

Write to a temporary file in the destination directory, then rename it over the destination with `mv`. A rename on the same filesystem is atomic. A temporary file in another directory on the same filesystem is still atomic: rename(2) moves between directories on one filesystem. Only a different filesystem (EXDEV) forces `mv` to copy and loses atomicity.

```bash
write_atomic() {
  local dest=$1
  local mode=${2:-0644}
  local dir
  dir=$(dirname -- "${dest}")
  local tmp
  tmp=$(mktemp "${dir}/.${dest##*/}.XXXXXX")
  TMP_FILES+=("${tmp}")
  if ! produce_content > "${tmp}"; then
    rm -f -- "${tmp}"
    return 1
  fi
  chmod "${mode}" "${tmp}"
  mv -- "${tmp}" "${dest}"
}
```

Register the temporary file in `TMP_FILES` before writing. Set the final permissions before the rename. Never write directly to the destination. The mode argument defaults to `0644`; pass a restrictive mode for sensitive files and an executable mode for executables.

## Timeouts

Use `timeout` when the script requires a deadline. Probe it with `command -v` and fail when it is missing:

```bash
if command -v timeout >/dev/null 2>&1; then
  status=0
  timeout 30s curl --fail --silent --show-error "${url}" || status=$?
  if (( status == 124 )); then
    echo 'command timed out' >&2
    exit 1
  elif (( status != 0 )); then
    exit "${status}"
  fi
else
  echo 'timeout is required' >&2
  exit 1
fi
```

`timeout` exits 124 when the command terminates after the initial timeout signal. With `--kill-after`, `timeout` exits 137 when `timeout` must send `SIGKILL` because the command continues after the initial timeout signal. Check for 124, and for 137 when you use `--kill-after`, before you treat the command as failed.

On macOS, use `gtimeout` when GNU coreutils is installed:

```bash
gtimeout 30s curl --fail --silent --show-error "${url}"
```

When neither command exists and `setsid` is available, start the child in its own process group and use a watchdog:

```bash
setsid bash -c 'echo $$ >"$1"; exec run_child' _ "${pidfile}" &
for _ in 1 2 3 4 5; do
  [[ -s "${pidfile}" ]] && break
  sleep 1
done
if [[ ! -s "${pidfile}" ]]; then
  err "child did not start"
  exit 1
fi
child_pid=$(< "${pidfile}")
(
  exec 9>&- 2>/dev/null || true
  sleep 30
  kill -TERM -- "-${child_pid}" 2>/dev/null || true
  sleep 5
  kill -KILL -- "-${child_pid}" 2>/dev/null || true
) &
watchdog=$!
status=0
wait "${child_pid}" || status=$?
kill "${watchdog}" 2>/dev/null || true
wait "${watchdog}" 2>/dev/null || true
exit "${status}"
```

This sample uses the child PID capture explained in the Signals section.

`setsid` execs an external program; `run_child` must be an external command, not a shell function.

`setsid` is part of util-linux. Stock macOS does not provide it. Without `setsid`, use a watchdog that signals the child PID and accept that grandchildren may survive.

## Exit codes

Use these conventional exit codes for consistency with the shell ecosystem. Codes 0, 1, 2, 126, 127, and 128+N are conventional shell exit codes. Bash built-ins return 2 for incorrect usage, and common CLI parsers use 2 for invalid arguments. Avoid 64, the BSD sysexits EX_USAGE code; FreeBSD deprecates the interface, discourages its use, and notes that it is not portable:

| Code  | Meaning                                     |
| ----- | ------------------------------------------- |
| 0     | Success                                     |
| 1     | General error                               |
| 2     | Misuse of a shell built-in or invalid usage |
| 126   | Command found but not executable            |
| 127   | Command not found                           |
| 128+N | Terminated by signal N                      |

Define named constants for domain-specific error codes. Never use a bare integer when a named constant applies:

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

Route all output through timestamped helpers. Define them near the top of every script that emits more than one message:

```bash
err() {
  printf '[%s] ERROR: %s\n' "$(date +'%Y-%m-%dT%H:%M:%S%z')" "$*" >&2
}

warn() {
  printf '[%s] WARN: %s\n' "$(date +'%Y-%m-%dT%H:%M:%S%z')" "$*" >&2
}

info() {
  printf '[%s] INFO: %s\n' "$(date +'%Y-%m-%dT%H:%M:%S%z')" "$*"
}
```

## Checking return values

Always check return values for commands that can fail silently. A plain `cd` failure aborts under `set -e`. `errexit` does not exit for a `cd` failure in these contexts:

- an `if`, `elif`, `while`, or `until` condition
- the left side of an AND list or an OR list
- a non-final pipeline stage
- a command prefixed with `!`
- a function called from any of these

With `pipefail` set (the file's baseline), a failing non-final pipeline stage makes the pipeline return non-zero, so `errexit` exits. The non-final-stage exemption applies only when `pipefail` is off.

```bash
# Wrong: a plain cd failure aborts without a clear diagnostic
cd "${dir}"
rm file

# Right: explicit guard
cd "${dir}" || { err "cannot cd to ${dir}"; exit 1; }
```

Capture `${PIPESTATUS[@]}` immediately after a pipeline when you need the exit status of each stage:

```bash
if ! cat "${file}" | process_data | store_output; then
  pipe_status=("${PIPESTATUS[@]}")
  if [[ "${pipe_status[0]}" -ne 0 ]]; then
    err "cat failed"; exit 1
  fi
  if [[ "${pipe_status[1]}" -ne 0 ]]; then
    err "process_data failed"; exit 1
  fi
  if [[ "${pipe_status[2]}" -ne 0 ]]; then
    err "store_output failed"; exit 1
  fi
fi
```

Under the `set -euo pipefail` baseline, a failing pipeline exits before the capture. Run the pipeline in an `if` or `||` context, or suspend `errexit` around it.

## Choosing between `if`, `&&`, and `||`

These rules apply to shell command lists, not to logical operators inside `(( ))` or `[[ ]]`. Apply the rules in order:

1. Use `if` as the default for control flow. Use `if` for multiple commands, `elif` or `else` branches, and code that preserves a command status.
2. Use `||` for a single failure guard that reports the failure and exits or returns. Cleanup and predicate functions may return without a message.
3. Use `&&` only for one success-only action when failure of the test is not an error. A function or script returns the status of its last command. Do not use `&&` as the last command of a function or script.
4. Never use `A && B || C` as if-then-else. The `|| C` branch runs when `A` or `B` fails.

`if` conditions and the left side of `&&` or `||` suppress `errexit` for the tested command. Check the failure explicitly. In a list that is not a condition, the command after the final operator does not receive the `errexit` exemption.

Some commands exit non-zero for legitimate reasons. Use `|| true`, a status capture, or a conditional test or block to handle those exits intentionally. Document intentional suppression with an inline comment as the Intentional error suppression section requires.

Ask the user when the choice changes observable behavior and the request does not specify the behavior. Follow the clarification protocol in `SKILL.md`.

## Intentional error suppression

Document every deliberate suppression with an inline comment:

```bash
# pkill returns 1 when no matching process is found: treat as success
pkill -f myapp || true

# diff returns 1 when files differ: we only care about exit 2 (error)
diff file_a file_b > patch.diff || [[ $? -eq 1 ]]
```
