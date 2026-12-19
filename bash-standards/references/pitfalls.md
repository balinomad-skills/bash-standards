# Common pitfalls

Patterns that are syntactically valid Bash but behaviorally wrong. Flag these during review; never introduce them in new code.

## Subshell variable scoping in pipes

Piping to `while` runs the loop body in a subshell by default, so variable assignments inside the loop do not propagate back to the parent shell. With `shopt -s lastpipe` (Bash 4.2+) and job control off, the last pipeline element runs in the current shell, so the loop body and its assignments do propagate.

```bash
# Bug: last_line is always "NULL" after the loop exits
last_line="NULL"
your_command | while read -r line; do
  last_line="${line}"
done
echo "${last_line}"   # prints "NULL"

# Fix: use process substitution; the while body runs in the current shell
last_line="NULL"
while IFS= read -r line; do
  last_line="${line}"
done < <(your_command)
echo "${last_line}"   # prints the actual last line
```

When you need the entire output as an array, use `readarray` (Bash 4.0+):

```bash
readarray -t lines < <(your_command)
if ((${#lines[@]})); then
  echo "${lines[-1]}"   # Bash 4.2+; use ${lines[${#lines[@]}-1]} for 4.0 and 4.1
fi
```

Guard the index. An empty result makes `${lines[-1]}` a bad array subscript.

Bash 3.2 has no `readarray`. Use a `while IFS= read -r` loop.

## `local` masks command exit status

`local var=$(cmd)` hides the exit status of `cmd` from `set -e`.

```bash
# Bug: even if 'compute_value' fails, the function continues
process() {
  local result=$(compute_value)
}

# Fix: separate declaration from assignment
process() {
  local result
  result=$(compute_value)   # exit status now visible to set -e
}
```

See `functions.md` for the declaration rule.

## Integer vs lexicographic comparison in [[…]]

`<` and `>` inside `[[…]]` compare strings lexicographically, not numerically. `"9" > "10"` is lexicographically true.

```bash
# Bug: fires when count=9 because "9" > "10" lexicographically
if [[ "${count}" > 10 ]]; then
  echo "too many"
fi

# Fix: use arithmetic operators
if [[ "${count}" -gt 10 ]]; then echo "too many"; fi
if (( count > 10 )); then echo "too many"; fi
```

## cd failure

Always guard `cd` explicitly.

```bash
# Risky under set -e: a plain cd failure aborts; without errexit the script continues in the previous directory
cd "${target_dir}"
rm -rf ./*

# Safe
cd "${target_dir}" || { err "cannot cd to ${target_dir}"; exit 1; }
rm -rf ./*
```

See `error-handling.md` for the `errexit` rule.

## Hostile filenames

A filename can contain spaces, newlines, glob characters, and a leading `-`. Never parse `ls` output and never split a filename on whitespace.

```bash
# Bug: breaks on spaces, newlines, and glob characters
for file in $(ls); do
  process "${file}"
done

# Bug: word splitting and glob expansion
for file in ${files}; do
  process "${file}"
done
```

Use NUL-delimited output for filesystem traversal. `find -print0` and `read -r -d ''` preserve every byte except NUL:

```bash
find . -type f -print0 > "${list}" || { err "find failed"; exit 1; }
while IFS= read -r -d '' file; do
  process "${file}"
done < "${list}"
```

See `formatting.md` for the `read -d ''` rule.

`xargs -0` consumes the same stream. Use `-r` on GNU `xargs` so an empty match does not run the command:

```bash
find . -type f -print0 | xargs -0 -r process --
```

See `portability.md` for GNU and BSD `xargs` differences.

`mapfile -d ''` stores NUL-delimited paths in an array on Bash 4.4 and later:

```bash
find . -type f -print0 > "${list}" || { err "find failed"; exit 1; }
mapfile -d '' -t files < "${list}"
for file in "${files[@]}"; do
  process "${file}"
done
```

For Bash 4.0 through 4.3, use the `read` loop. Bash 3.2 has no `mapfile`.

Pass `--` before a filename operand and prefix globs with `./`:

```bash
# Bug: a file named '-rf' in the current directory causes 'rm -v -rf'
rm -v *

# Fix: use './' prefix
rm -v ./*

# Fix: use '--' to signal end of options
rm -v -- *
```

See `security.md` for glob safety.

An unmatched glob remains literal unless `nullglob` is set. See Unintended globbing in for loops for the guard.

## "$@" vs "$*"

`"$@"` preserves argument boundaries. `"$*"` joins all arguments into one word.

```bash
# Correct: forward all arguments intact
forward() {
  other_cmd "$@"
}

# Bug: collapses "foo bar" "baz" into the single string "foo bar baz"
forward() {
  other_cmd "$*"
}

# Demonstrating the difference
show() {
  echo "count: $#"
  for arg in "$@"; do echo "  arg: ${arg}"; done
}

show "foo bar" "baz"
# count=2, arg="foo bar", arg="baz"

forward_star() {
  show "$*"
}
forward_star "foo bar" "baz"
# count=1, arg="foo bar baz"
```

See `formatting.md` for the argument-forwarding rule.

## Unquoted variable expansion

Unquoted expansion performs word splitting and glob expansion.

```bash
file="my report.txt"

# Bug: rm receives two arguments: "my" and "report.txt"
rm $file

# Bug: if the value contains '*' and a matching file exists, globs expand to filenames
pattern="*.log"
echo $pattern   # prints filenames when matches exist, otherwise the literal string

# Fix: always quote
rm "${file}"
echo "${pattern}"
```

See `formatting.md` for the quoting rule.

## Unbound variables under set -u

`set -u` exits the script on an unset variable without a default. Optional variables must provide a default:

```bash
# Bug: exits immediately if OPTIONAL_VAR is not in the environment
echo "${OPTIONAL_VAR}"

# Fix: provide a default (empty or otherwise)
echo "${OPTIONAL_VAR:-}"
echo "${OPTIONAL_VAR:-default_value}"
```

## set -e and conditional chains

`errexit` does not exit when a command on the left of `||` or `&&` fails. In `main_cmd || cleanup`, a failed `main_cmd` is hidden when `cleanup` succeeds because the list returns 0. If `cleanup` fails, `errexit` exits with the cleanup status and no diagnostic. `main_cmd || { cleanup; exit 1; }` does not guarantee exit 1 when `cleanup` fails because `errexit` exits first with the cleanup status.

Choose the status policy explicitly. When the main status is only a trigger, report cleanup failure and exit with the fixed failure status:

```bash
main_cmd || {
  cleanup || err "cleanup failed"
  exit 1
}
```

When the caller needs the original status, preserve it and report cleanup failure:

```bash
if main_cmd; then
  :
else
  main_status=$?
  if ! cleanup; then
    err "cleanup failed"
  fi
  exit "${main_status}"
fi
```

## Modifying readonly variables

A script cannot reassign a `readonly` variable. An attempt to reassign the variable is a fatal runtime error, not a warning.

```bash
readonly CONFIG="/etc/app.conf"
CONFIG="/tmp/test.conf"   # Fatal: CONFIG: readonly variable

# Fix: don't mark a variable readonly if it may need to change,
# or use a separate non-readonly variable for overrides in tests
```

## Unintended globbing in for loops

A `for` loop over an unquoted glob that matches nothing iterates once with the literal glob string.

```bash
# Bug: if no .log files exist, 'f' is the string "*.log"
for f in *.log; do
  process "${f}"
done

# Fix: check that files exist, or use nullglob
shopt -s nullglob
for f in *.log; do
  process "${f}"
done
shopt -u nullglob
```

## Arithmetic expressions that evaluate to zero exit non-zero

The exit status is 0 when the result is non-zero and 1 when it is zero; it is not the numeric result. A result of 0 (mathematically zero or false) exits 1, which triggers `set -e`.

```bash
set -euo pipefail
count=0

(( count++ ))   # BUG: count is 0, so (( 0++ )) evaluates to 0 → exit 1 → script aborts
(( count += 1 )) # BUG: exits 1 only when the result is 0, for example when count is -1
(( total = a - b )) # BUG: if a == b the result is 0 → exit 1
```

Chain with `|| true` to absorb the non-zero exit. Use this form when the zero-result is mathematically valid and not an error:

```bash
(( count++ )) || true          # Safe: zero result is not an error
(( count += 1 )) || true       # Safe
(( total = a - b )) || true    # Safe

# Or use the prefix form for increment: it evaluates to the *new* value,
# so it only exits 1 if count was already -1 and wraps to 0
(( ++count ))                  # Safe only if count >= 0 beforehand; still risky
```

Use the `|| true` form by default. Add a comment when the variable could legitimately reach zero to explain why the suppression is intentional:

```bash
# count starts at 0; increment before first use: zero result is expected here
(( count++ )) || true
```

### When to use `(( ))` vs `[[ ]]` arithmetic

Use `(( ))` for mutation (increment, decrement, compound assignment). Use `[[ -gt / -eq / … ]]` or `(( ))` inside `if` for comparisons. `if` suppresses `errexit`, so a zero comparison result is safe there:

```bash
# Safe: 'if' context suppresses errexit regardless of result
if (( count == 0 )); then
  echo "nothing to process"
fi

# Safe: same for while
while (( retries > 0 )); do
  attempt && break
  (( retries-- )) || true   # mutation outside a conditional: needs || true
done
```

See `formatting.md` for the arithmetic rule.

## Commands with legitimate non-zero exits

Several standard commands exit non-zero in non-error situations. Under `set -e`, each one is a latent crash. Know the list and guard each command as shown below.

- `grep`
  - Exit statuses: 1 = no match, 2 = error.
  - Safe patterns: `grep … || true`; `grep … || [[ $? -le 1 ]]`.
- `diff`
  - Exit statuses: 1 = files differ, 2 = error.
  - Safe pattern: `diff … || [[ $? -eq 1 ]]`.
- `pkill` / `killall`
  - Exit status: 1 = no matching process.
  - Safe pattern: `pkill … || true`.
- `flock`
  - Exit status: 1 = lock not acquired (with `-n`).
  - Safe pattern: `if flock -n …`.
- `read`
  - Exit status: 1 = EOF reached.
  - Safe pattern: `while IFS= read -r line || [[ -n "${line}" ]]; do`.
- `(( expr ))`
  - Exit status: 1 = expression evaluates to 0.
  - Safe pattern: `(( expr )) || true`.
- `type -P`
  - Exit status: 1 = command not found.
  - Safe pattern: use inside `if` or check `|| true`.
- `wait $pid`
  - Exit status: inherited from the waited process.
  - Safe pattern: capture and test explicitly.

`mapfile` and `readarray` return 0 on empty input in Bash 4.0 and later. Do not add `|| true`, because that guard hides read failures. If a specific Bash build returns non-zero, name that build and guard only that build.

```bash
# grep: capturing match count without crashing on no-match
code=0
matches=$(grep -c "pattern" file) || code=$?
if (( code == 2 )); then
  err "grep failed"
  exit 1
fi
if (( code == 1 )); then
  info "no matches found"
fi

# diff: distinguish "files differ" from "diff error"
diff expected.txt actual.txt > delta.patch || {
  code=$?
  if [[ "${code}" -ne 1 ]]; then   # 1 = files differ (expected); 2 = real error
    err "diff failed with error ${code}"
    exit 1
  fi
}

# read at EOF: the || guard prevents set -e from firing on the final read
while IFS= read -r line || [[ -n "${line}" ]]; do
  process "${line}"
done < input.txt
```

Always document why a non-zero exit is ignored. A bare guard without a comment looks like suppressed negligence. A comment communicates intent:

```bash
# grep exits 1 when there are no stale lock files: that is the normal case
code=0
grep -r "LOCK" "${STATE_DIR}" > "${stale_list}" || code=$?
if (( code == 2 )); then
  err "grep error: ${STATE_DIR}"
  exit 1
fi
```
