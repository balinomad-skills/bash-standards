# Formatting

## Shebang

Always use the env-portable form:

```bash
#!/usr/bin/env bash
```

Never use `#!/bin/bash`. It assumes bash lives at `/bin/bash`, which breaks on
macOS with Homebrew bash, NixOS, and many container base images.

## Indentation

Do not switch indentation style mid-file or mid-project. If an existing file
uses 2 spaces, continue with 2 spaces. If it uses 4 spaces or tabs, match
that. When starting a new project or file with no established convention,
choose one style and apply it everywhere — the choice itself matters less
than the consistency.

The only mandatory exception: use a literal tab (never spaces) for the body
of a `<<-` tab-indented here-document.

## Line length

Maximum 80 characters per line. Break long commands with `\` and indent the
continuation:

```bash
# Good
curl \
  --silent \
  --fail \
  --header "Authorization: Bearer ${TOKEN}" \
  "${API_ENDPOINT}/data"
```

Paths and URLs may exceed 80 chars when they cannot sensibly be split. Assign
them to a named variable first:

```bash
# Good
readonly REPORT_PATH="/var/log/myapp/reports/weekly-summary.csv"
cat "${REPORT_PATH}"
```

## Quoting

Always quote strings containing variables, command substitutions, spaces, or
shell meta-characters:

```bash
# Good
echo "${message}"
rm -f "${temp_dir}/${filename}"
cp "${src}" "${dest}/${basename}"

# Bad — word splitting and glob expansion hazards
echo $message
rm -f $temp_dir/$filename
```

Use single quotes for literal strings where no substitution is intended:

```bash
echo 'price is $0.00 today'
grep 'pattern with spaces'
```

Use `"$@"` to forward arguments. Never use `$*` to pass argument lists: `"$*"`
joins all arguments into one word, while unquoted `$*` word-splits that word.

## Variable expansion

Prefer brace-delimited expansion: `"${var}"` over `"$var"`. Braces are
required to avoid ambiguity with concatenation and to keep the style
consistent across all usages.

```bash
echo "${name}_backup"   # Good — braces prevent reading 'name_backup' as the variable
echo "$name_backup"     # Bad  — reads as the variable 'name_backup'
```

Always double-quote command substitution when assigning to a variable:

```bash
now="$(date --iso-8601=seconds)"   # Good
```

## Pipelines

Keep a pipeline on one line when it fits within 80 chars. Otherwise split at
one stage per line with the pipe character leading the continuation:

```bash
# Good — fits on one line
grep pattern file | sort

# Good — long pipeline, pipe leads each continuation
generate_report \
  | filter_errors \
  | sort --unique \
  | tee output.log
```

## Control flow

Put `; then` on the same line as `if`, and `; do` on the same line as `for`,
`while`, and `until`. Put `else`, `elif`, `fi`, and `done` on their own lines,
aligned with the opening keyword:

```bash
for item in "${items[@]}"; do
  if [[ "${item}" == "skip" ]]; then
    continue
  elif [[ -z "${item}" ]]; then
    warn "empty item — skipping"
    continue
  fi
  process "${item}"
done
```

## Case statements

Indent alternatives one level from `case`. Use `;;` on its own line for
multi-line branches; on the same line for single-statement branches:

```bash
case "${action}" in
  start)
    start_service
    log_event "service started"
    ;;
  stop)
    stop_service
    ;;
  status) show_status ;;
  *)
    err "unknown action: ${action}"
    exit 2
    ;;
esac
```

## Conditional tests

Use `[[…]]` for all conditional tests. Never use `[…]`, `test`, or
`/usr/bin/[` — `[[…]]` avoids word splitting, handles empty strings correctly,
and supports regex matching.

```bash
# Good
if [[ -f "${file}" ]]; then … fi
if [[ "${name}" == "root" ]]; then … fi
if [[ "${line}" =~ ^[0-9]+$ ]]; then … fi

# Bad
if [ -f "$file" ]; then … fi
if test -f "$file"; then … fi
```

Use `-eq`, `-gt`, `-lt`, `-ge`, `-le` for integer comparisons inside `[[…]]`.
Use `((…))` for arithmetic expressions — it reads more naturally and supports
C-style operators:

```bash
if [[ "${count}" -gt 0 ]]; then … fi   # OK in [[]]
if (( count > 0 )); then … fi          # Preferred for arithmetic
```

Never use `<` or `>` inside `[[…]]` for numbers — they perform lexicographic
comparison. See pitfalls.md for examples of the resulting bug.

## Command substitution

Always use `$(…)`, never backticks. Backticks require escaping when nested
and are visually harder to distinguish from single quotes:

```bash
result="$(some_command "$(inner_command)")"   # Good — nesting is clear
result="`some_command \`inner_command\``"     # Bad
```

## Arithmetic

Use `((…))` for all integer arithmetic. Never use `expr` or `let`:

```bash
(( total = base + tax ))
(( i++ ))
result=$(( width * height ))

# Bad
total=$(expr "$base" + "$tax")
let total=base+tax
```

## Sequences

Use brace expansion or C-style `for` loops, not `seq`:

```bash
for i in {1..10}; do … done           # Good — no subshell

n=10
for (( i = 0; i < n; i++ )); do … done   # Good — works with variables

for i in $(seq 1 10); do … done       # Bad — spawns a subshell unnecessarily
```

## Arrays

Declare arrays explicitly. Always expand with `"${array[@]}"`:

```bash
declare -a flags=( --verbose --output="${dest}" )
flags+=( --retry=3 )
some_command "${flags[@]}"
```

Never store a list of values in a plain string:

```bash
# Bad — quoting inside a string is unreliable
flags="--foo --bar=baz with spaces"
some_command $flags   # word splitting produces wrong argument split

# Good
declare -a flags=( --foo "--bar=baz with spaces" )
some_command "${flags[@]}"
```
