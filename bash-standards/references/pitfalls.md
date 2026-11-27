# Common pitfalls

## Subshell variable scoping in pipes

Piping to `while` runs the loop body in a subshell. Variable assignments inside
the loop do not propagate back to the parent shell.

```bash
# Bug — last_line is always "NULL" after the loop exits
last_line="NULL"
your_command | while read -r line; do
  last_line="${line}"
done
echo "${last_line}"   # prints "NULL"

# Fix — use process substitution; the while body runs in the current shell
last_line="NULL"
while read -r line; do
  last_line="${line}"
done < <(your_command)
echo "${last_line}"   # prints the actual last line
```

When you need the entire output as an array, use `readarray` (bash 4+):

```bash
readarray -t lines < <(your_command)
echo "${lines[-1]}"   # last element
```

## local masking command exit status

`local var=$(cmd)` always exits 0, because `local` itself exits 0 and its
return status shadows `cmd`'s exit status. Under `set -e`, this silently
swallows failures.

```bash
# Bug — even if 'compute_value' fails, the function continues
process() {
  local result=$(compute_value)
}

# Fix — separate declaration from assignment
process() {
  local result
  result=$(compute_value)   # exit status now visible to set -e
}
```

## Integer vs lexicographic comparison in [[…]]

`<` and `>` inside `[[…]]` compare strings lexicographically, not numerically.
`"9" > "10"` is lexicographically true.

```bash
# Bug — fires when count=9 because "9" > "10" lexicographically
if [[ "${count}" > 10 ]]; then
  echo "too many"
fi

# Fix — use arithmetic operators
if [[ "${count}" -gt 10 ]]; then echo "too many"; fi
if (( count > 10 )); then echo "too many"; fi
```

## cd failure

`cd` with a bad path aborts under `set -e` unless it runs in an
`errexit`-suppressed context: an `if`, `elif`, `while`, or `until` condition;
the left side of an AND list or an OR list; a non-final pipeline stage; a
command prefixed with `!`; or a function called from any of these. Always guard
`cd` explicitly.

```bash
# Risky — a plain cd failure aborts without a clear diagnostic
cd "${target_dir}"
rm -rf ./*

# Safe
cd "${target_dir}" || { err "cannot cd to ${target_dir}"; exit 1; }
rm -rf ./*
```

## Filenames beginning with dashes

Filenames that start with `-` are parsed as flags by most commands.

```bash
# Bug — a file named '-rf' in the current directory causes 'rm -v -rf'
rm -v *

# Fix — use './' prefix
rm -v ./*

# Fix — use '--' to signal end of options
rm -v -- *
```

## "\$@" vs "$\*"

`"$@"` preserves each argument as a separate word, including arguments that
contain spaces. `"$*"` joins all arguments into one word, destroying spacing.

```bash
# Correct — forward all arguments intact
forward() {
  other_cmd "$@"
}

# Bug — collapses "foo bar" "baz" into the single string "foo bar baz"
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

## Unquoted variable expansion

Unquoted variables undergo word splitting (on `IFS`) and glob expansion. Both
produce silent, context-dependent bugs.

```bash
file="my report.txt"

# Bug — rm receives two arguments: "my" and "report.txt"
rm $file

# Bug — if the value contains '*', globs expand to filenames
pattern="*.log"
echo $pattern   # prints filenames, not the literal string

# Fix — always quote
rm "${file}"
echo "${pattern}"
```

## Unbound variables under set -u

`set -u` exits the script on any reference to an unset variable. Optional
variables must provide a default:

```bash
# Bug — exits immediately if OPTIONAL_VAR is not in the environment
echo "${OPTIONAL_VAR}"

# Fix — provide a default (empty or otherwise)
echo "${OPTIONAL_VAR:-}"
echo "${OPTIONAL_VAR:-default_value}"
```

## set -e and conditional chains

Commands inside `if`, `||`, and `&&` are exempt from `errexit`. This is correct
for simple cases but can mask failures in chains:

```bash
# Bug — if cleanup fails, nothing reports it
main_cmd || cleanup

# Explicit
main_cmd || { cleanup; exit 1; }
```

## Modifying readonly variables

`readonly` variables cannot be reassigned. Attempting to do so is a fatal
runtime error, not a warning.

```bash
readonly CONFIG="/etc/app.conf"
CONFIG="/tmp/test.conf"   # Fatal: CONFIG: readonly variable

# Fix — don't mark a variable readonly if it may need to change,
# or use a separate non-readonly variable for overrides in tests
```

## Unintended globbing in for loops

A `for` loop over an unquoted glob that matches nothing iterates once with the
literal glob string.

```bash
# Bug — if no .log files exist, 'f' is the string "*.log"
for f in *.log; do
  process "${f}"
done

# Fix — check that files exist, or use nullglob
shopt -s nullglob
for f in *.log; do
  process "${f}"
done
shopt -u nullglob
```

## Arithmetic expressions that evaluate to zero exit non-zero

`(( expr ))` uses the arithmetic result as the exit status: a result of 0
(mathematically zero / false) exits 1, which triggers `set -e`. This is the
most common cause of surprise crashes under strict mode.

```bash
set -euo pipefail
count=0

(( count++ ))   # BUG — count is 0, so (( 0++ )) evaluates to 0 → exit 1 → script aborts
(( count += 1 )) # BUG — exits 1 only when the result is 0, for example when count is -1
(( total = a - b )) # BUG — if a == b the result is 0 → exit 1
```

The fix is to chain with `|| true` to explicitly absorb the non-zero exit when
the zero-result is mathematically valid and not an error condition:

```bash
(( count++ )) || true          # Safe — zero result is not an error
(( count += 1 )) || true       # Safe
(( total = a - b )) || true    # Safe

# Or use the prefix form for increment — it evaluates to the *new* value,
# so it only exits 1 if count was already -1 and wraps to 0
(( ++count ))                  # Safe only if count >= 0 beforehand — still risky
```

The `|| true` form is always the clearest. Add a comment when the variable
could legitimately reach zero to explain why the suppression is intentional:

```bash
# count starts at 0; increment before first use — zero result is expected here
(( count++ )) || true
```

**When to use `(( ))` vs `[[ ]]` arithmetic:**

Use `(( ))` for mutation (increment, decrement, compound assignment).
Use `[[ -gt / -eq / … ]]` or `(( ))` inside `if` for comparisons — `if`
suppresses `errexit` so a zero comparison result is safe there:

```bash
# Safe — 'if' context suppresses errexit regardless of result
if (( count == 0 )); then
  echo "nothing to process"
fi

# Safe — same for while
while (( retries > 0 )); do
  attempt && break
  (( retries-- )) || true   # mutation outside a conditional: needs || true
done
```

## Commands with legitimate non-zero exits

Several standard commands exit non-zero in non-error situations. Under
`set -e`, each one is a latent crash. Know the list and guard accordingly.

| Command                 | Non-zero exit meaning                         | Safe pattern                                     |
| ----------------------- | --------------------------------------------- | ------------------------------------------------ |
| `grep`                  | 1 = no match, 2 = error                       | `grep … \|\| true` or check `[[ $? -le 1 ]]`     |
| `diff`                  | 1 = files differ, 2 = error                   | `diff … \|\| [[ $? -eq 1 ]]`                     |
| `pkill` / `killall`     | 1 = no matching process                       | `pkill … \|\| true`                              |
| `flock`                 | 1 = lock not acquired (with `-n`)             | guard with `if flock -n …`                       |
| `read`                  | 1 = EOF reached                               | `while read -r line \|\| [[ -n "${line}" ]]; do` |
| `mapfile` / `readarray` | non-zero on empty input in some bash versions | `mapfile … \|\| true`                            |
| `(( expr ))`            | 1 = expression evaluates to 0                 | `(( expr )) \|\| true`                           |
| `type -P`               | 1 = command not found                         | use inside `if` or check `\|\| true`             |
| `wait $pid`             | inherits the exit code of the waited process  | capture and test explicitly                      |

```bash
# grep — capturing match count without crashing on no-match
matches=$(grep -c "pattern" file) || true
if [[ "${matches}" -eq 0 ]]; then
  info "no matches found"
fi

# diff — distinguish "files differ" from "diff error"
diff expected.txt actual.txt > delta.patch || {
  code=$?
  if [[ "${code}" -ne 1 ]]; then   # 1 = files differ (expected); 2 = real error
    err "diff failed with error ${code}"
    exit 1
  fi
}

# read at EOF — the || guard prevents set -e from firing on the final read
while IFS= read -r line || [[ -n "${line}" ]]; do
  process "${line}"
done < input.txt
```

Always document why `|| true` is present. Bare `|| true` without a comment
looks like suppressed negligence; with a comment it communicates intent:

```bash
# grep exits 1 when there are no stale lock files — that is the normal case
grep -r "LOCK" "${STATE_DIR}" > "${stale_list}" || true
```
