# Common pitfalls

Patterns that are syntactically valid Bash but behaviourally wrong. Flag these during review; never introduce them in new code.

## Subshell variable scoping in pipes

Piping to `while` runs the loop body in a subshell. Variable assignments inside the loop do not propagate back to the parent shell.

```bash
# Bug: last_line is always "NULL" after the loop exits
last_line="NULL"
your_command | while read -r line; do
  last_line="${line}"
done
echo "${last_line}"   # prints "NULL"

# Fix: use process substitution; the while body runs in the current shell
last_line="NULL"
while read -r line; do
  last_line="${line}"
done < <(your_command)
echo "${last_line}"   # prints the actual last line
```

When you need the entire output as an array, use `readarray` (Bash 4.0+):

```bash
readarray -t lines < <(your_command)
echo "${lines[-1]}"   # Bash 4.2+; use ${lines[${#lines[@]}-1]} for 4.0 and 4.1
```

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
# Risky: a plain cd failure aborts without a clear diagnostic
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

Use NUL-delimited output for filesystem traversal. `find -print0` and `read -d ''` preserve every byte except NUL:

```bash
while IFS= read -r -d '' file; do
  process "${file}"
done < <(find . -type f -print0)
```

See `formatting.md` for the `read -d ''` rule.

`xargs -0` consumes the same stream. Use `-r` on GNU `xargs` so an empty match does not run the command:

```bash
find . -type f -print0 | xargs -0 -r process --
```

See `portability.md` for GNU and BSD `xargs` differences.

`mapfile -d ''` stores NUL-delimited paths in an array on Bash 4.4 and later:

```bash
mapfile -d '' -t files < <(find . -type f -print0)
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
# With "$@": count=2, arg="foo bar", arg="baz"  ← correct
# With "$*": count=1, arg="foo bar baz"          ← wrong
```

See `formatting.md` for the argument-forwarding rule.

## Unquoted variable expansion

Unquoted expansion performs word splitting and glob expansion.

```bash
file="my report.txt"

# Bug: rm receives two arguments: "my" and "report.txt"
rm $file

# Bug: if the value contains '*', globs expand to filenames
pattern="*.log"
echo $pattern   # prints filenames, not the literal string

# Fix: always quote
rm "${file}"
echo "${pattern}"
```

See `formatting.md` for the quoting rule.

## Unbound variables under set -u

`set -u` exits the script on any reference to an unset variable. Optional variables must provide a default:

```bash
# Bug: exits immediately if OPTIONAL_VAR is not in the environment
echo "${OPTIONAL_VAR}"

# Fix: provide a default (empty or otherwise)
echo "${OPTIONAL_VAR:-}"
echo "${OPTIONAL_VAR:-default_value}"
```

## set -e and conditional chains

`errexit` does not exit when a command on the left of `||` or `&&` fails. This behavior can hide a failed cleanup.

```bash
# Bug: if cleanup fails, nothing reports it
main_cmd || cleanup

# Explicit
main_cmd || { cleanup; exit 1; }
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

`(( expr ))` uses the arithmetic result as the exit status. A result of 0 (mathematically zero or false) exits 1, which triggers `set -e`. This is the most common cause of surprise crashes under strict mode.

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

Several standard commands exit non-zero in non-error situations. Under `set -e`, each one is a latent crash. Know the list and guard each command as the table shows.

| Command             | Non-zero exit meaning                        | Safe pattern                                     |
| ------------------- | -------------------------------------------- | ------------------------------------------------ |
| `grep`              | 1 = no match, 2 = error                      | `grep … \|\| true` or check `[[ $? -le 1 ]]`     |
| `diff`              | 1 = files differ, 2 = error                  | `diff … \|\| [[ $? -eq 1 ]]`                     |
| `pkill` / `killall` | 1 = no matching process                      | `pkill … \|\| true`                              |
| `flock`             | 1 = lock not acquired (with `-n`)            | guard with `if flock -n …`                       |
| `read`              | 1 = EOF reached                              | `while read -r line \|\| [[ -n "${line}" ]]; do` |
| `(( expr ))`        | 1 = expression evaluates to 0                | `(( expr )) \|\| true`                           |
| `type -P`           | 1 = command not found                        | use inside `if` or check `\|\| true`             |
| `wait $pid`         | inherits the exit code of the waited process | capture and test explicitly                      |

`mapfile` and `readarray` return 0 on empty input in Bash 4.0 through 5.3. Do not add `|| true`, because that guard hides read failures. If a specific Bash build returns non-zero, name that build and guard only that build.

```bash
# grep: capturing match count without crashing on no-match
matches=$(grep -c "pattern" file) || true
if [[ "${matches}" -eq 0 ]]; then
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

Always document why `|| true` is present. Bare `|| true` without a comment looks like suppressed negligence. A comment communicates intent:

```bash
# grep exits 1 when there are no stale lock files: that is the normal case
grep -r "LOCK" "${STATE_DIR}" > "${stale_list}" || true
```
