# Functions

## Declaration style

For new files and new projects with no established convention, use the POSIX-compatible parenthesis form without the `function` keyword:

```bash
do_thing() {
  …
}
```

If a file already uses the `function` keyword throughout, match it:

```bash
function do_thing() {
  …
}
```

Never mix both forms in the same file. On a new file in an existing project, match the dominant pattern in the rest of the codebase. When no pattern exists, default to the parenthesis form.

```bash
# Bad: mixed declaration forms in one file
do_one() {
  …
}

function do_two() {
  …
}
```

## Local variables

Declare every variable created inside a function as `local`. Not doing so leaks the variable into the global scope and creates hard-to-trace bugs across function calls.

```bash
# Bad: 'i' and 'result' are global after this returns
compute() {
  i=0
  result=""
  for i in "$@"; do
    result+="${i} "
  done
  echo "${result}"
}

# Good
compute() {
  local i
  local result=""
  for i in "$@"; do
    result+="${i} "
  done
  echo "${result}"
}
```

When capturing command output into a local variable, declare and assign on separate lines. A combined `local var=$(cmd)` masks the exit status of `cmd` because `local` returns 0 for a valid declaration:

```bash
# Bad: exit status of 'get_value' is swallowed by 'local'
process() {
  local value=$(get_value)
}

# Good: exit status of 'get_value' is visible to set -e
process() {
  local value
  value=$(get_value)
}
```

A combined declaration masks the exit status of the command, so `local var=$(cmd)` behaves like `local var; var=$(cmd) || true`. Use a combined declaration only when you intentionally ignore the exit status; otherwise, declare and assign on separate lines. ShellCheck 0.12.0 flags `local var=$(cmd)` with SC2155 but does not flag an argument-default form such as `local prefix="${2:-$(basename -- "$1")}"`. The absence of a warning does not create an exception. The separate-line rule applies to the argument-default form unless you intentionally ignore the exit status. Suppress SC2155 only when you intentionally ignore the exit status; state the reason in the suppression comment.

## Docstring

Every function must have a header comment documenting its contract when it does any of the following:

- takes arguments
- writes output
- changes state
- can return a non-zero status

Every function in a file that another script sources must also have a header comment. The comment must be enough for a caller to use the function without reading its body.

```bash
#######################################
# Sync a local directory to S3.
# Globals:
#   AWS_REGION
#   S3_BUCKET
# Arguments:
#   $1  Local source directory path
#   $2  (optional) S3 key prefix; defaults to the directory basename
# Outputs:
#   Progress lines to STDOUT
# Returns:
#   0 on success
#   1 if source directory does not exist
#   2 if aws CLI is not installed
#######################################
sync_to_s3() {
  local src_dir="$1"
  local prefix
  prefix="${2:-$(basename "${src_dir}")}"

  if [[ ! -d "${src_dir}" ]]; then
    err "source directory not found: ${src_dir}"
    return 1
  fi
  if ! command -v aws &>/dev/null; then
    err "aws CLI is required but not installed"
    return 2
  fi
  aws s3 sync "${src_dir}" "s3://${S3_BUCKET}/${prefix}" \
    --region "${AWS_REGION}"
}
```

## Function location

Define all functions before the first call site. Group utilities before the functions that depend on those utilities. Define `main` last.

```bash
# Order: utilities → domain logic → entry point
log()        { … }
cleanup()    { … }
parse_args() { … }
run_sync()   { … }   # calls log, cleanup
main()       { … }   # calls parse_args, run_sync

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
  main "$@"
fi
```

## main()

Any executable script with more than one function must define a `main()` function. Sourced libraries do not define `main()`. They define functions only and carry no shebang or strict mode. Call `main` at the end of the file inside a source guard. The guard makes the script sourceable in test harnesses without executing logic.

```bash
main() {
  parse_args "$@"
  validate_env
  run_pipeline
}

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
  main "$@"
fi
```

## Single responsibility

Each function must do exactly one thing, describable in a single sentence. When you cannot describe a function without the word "and", split it into two.

```bash
# Bad: loads the config AND validates it
load_config() {
  config=$(< "${CONFIG_FILE}")
  : "${config:?config file is empty}"
}

# Good: each function does one job
load_config() {
  config=$(< "${CONFIG_FILE}")
}

validate_config() {
  : "${config:?config file is empty}"
}
```

## Output conventions

Apply the STDOUT and STDERR contract from `SKILL.md` to every function. The caller or user consumes return data and progress output on STDOUT. Error messages and warnings go to STDERR.

- Return 0 for success, non-zero for failure.
- When returning an error the caller must diagnose, emit an error message to STDERR in the same call. Predicate functions and cleanup or teardown paths may return non-zero without a message.

```bash
# Bad: caller has no information about what failed
open_config() {
  [[ -f "${config}" ]] || return 1
}

# Good
open_config() {
  if [[ ! -f "${config}" ]]; then
    err "config file not found: ${config}"
    return 1
  fi
}
```
