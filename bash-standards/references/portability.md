# Portability

## Target version

- Record the source of the target: user statement, project documentation, CI matrix, or container image.
- Do not use `BASH_VERSION` as the target. It reports the running shell.
- A shebang selects an interpreter. It does not enforce a version.
- macOS provides Bash 3.2.57 at `/bin/bash`. A Homebrew Bash can be newer. `/usr/bin/env bash` selects the first `bash` on `PATH`.

## Version guard

Call the guard before the first version-specific feature:

```bash
require_bash() {
  local major=$1 minor=${2:-0}
  if (( BASH_VERSINFO[0] < major ||
        (BASH_VERSINFO[0] == major && BASH_VERSINFO[1] < minor) )); then
    printf 'Bash %d.%d or later required; running %s\n' \
      "$major" "$minor" "$BASH_VERSION" >&2
    exit 1
  fi
}

require_bash 4 3
```

- `BASH_VERSINFO[0]` is the major version.
- `BASH_VERSINFO[1]` is the minor version.
- `BASH_VERSINFO` exists in Bash 2.0 and later.

## Feature matrix

| Feature                                 | First Bash | Notes                               |
| --------------------------------------- | ---------- | ----------------------------------- |
| `declare -A`                            | 4.0        | Associative arrays.                 |
| `mapfile` and `readarray`               | 4.0        | Not present in Bash 3.2.            |
| `globstar`                              | 4.0        | Requires `shopt -s globstar`.       |
| Read from negative array indices        | 4.2        | `${a[-1]}`.                         |
| Assign and unset negative array indices | 4.3        | `a[-1]=x` and `unset 'a[-1]'`.      |
| `wait -n`                               | 4.3        | Wait for the next child.            |
| `local -n` and `declare -n`             | 4.3        | Nameref variables.                  |
| `${var@Q}`                              | 4.4        | Shell-quoted expansion.             |
| `shopt -s inherit_errexit`              | 4.4        | Command substitutions inherit `-e`. |
| `EPOCHSECONDS` and `EPOCHREALTIME`      | 5.0        | Built-in epoch time.                |
| `SRANDOM`                               | 5.1        | Non-linear random source.           |

Features after Bash 5.1 are outside this matrix.

## Bash 3.2 fallbacks

| Feature                   | Bash 3.2 fallback                                                   |
| ------------------------- | ------------------------------------------------------------------- |
| Associative arrays        | `case` dispatch or parallel indexed arrays.                         |
| `mapfile` and `readarray` | Use the `mapfile` fallback below.                                   |
| Negative index            | `${arr[${#arr[@]}-1]}`                                              |
| `wait -n`                 | Wait for all children, or poll `jobs -pr`.                          |
| `local -n`                | Pass values explicitly. Never use `eval`.                           |
| `${var@Q}`                | `printf '%q' "$var"`                                                |
| `inherit_errexit`         | Test the command substitution status explicitly.                    |
| `globstar`                | Use `find`.                                                         |
| `EPOCHSECONDS`            | Use `date +%s`.                                                     |
| `SRANDOM`                 | Read from `/dev/urandom` with `od`. `$RANDOM` is not cryptographic. |

Bash 3.2 `mapfile` and `readarray` fallback:

```bash
while IFS= read -r line || [[ -n "${line}" ]]; do
  arr+=("${line}")
done < file
```

Test the command substitution status under Bash 3.2:

```bash
if ! output=$(command); then
  printf 'command failed\n' >&2
  exit 1
fi
```

## Utility portability

| Task                | GNU/Linux                   | macOS/BSD                        | Portable rule                                                                                    |
| ------------------- | --------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------ |
| In-place edit       | `sed -i`                    | `sed -i ''`                      | Use a temporary file and `mv`, or `sed -i.bak` and remove the backup.                            |
| Date parsing        | `date -d`                   | `date -j -f`                     | Probe `date -d`. Fall back to `date -j -f`. Fail when neither works.                             |
| Resolve path        | `readlink -f` or `realpath` | `readlink` has no `-f`           | Use `cd -P` plus `pwd -P` for directories. Avoid file canonicalization when possible.            |
| File metadata       | `stat -c`                   | `stat -f`                        | Probe `stat -c '%a'`. Fall back to `stat -f '%Lp'`.                                              |
| PCRE grep           | `grep -P`                   | Not available                    | Use `grep -E` or `perl`.                                                                         |
| Temporary file      | `mktemp`                    | `mktemp` needs a template        | `mktemp "${TMPDIR:-/tmp}/name.XXXXXX"`                                                           |
| Long options        | GNU `getopt`                | BSD `getopt` has no long options | Use `getopts` for short options. Parse long options manually.                                    |
| Locking             | `flock`                     | Not available                    | Use a `mkdir` lock with a stale-lock policy.                                                     |
| Timeout             | `timeout`                   | Not available                    | Use `gtimeout` when installed, or a watchdog. `setsid` adds group cleanup; stock macOS lacks it. |
| Empty `xargs` input | `xargs -r`                  | `xargs -r` is not supported      | Use `find ... -exec ... +`, or check that input exists.                                          |

Use `sed -E`, not `sed -r`, for extended regular expressions.

```bash
# Good
sed -E 's/(a|b)/c/'

# Bad: GNU-specific
sed -r 's/(a|b)/c/'
```

## Detection rules

- Use `command -v` to test for an external command.
- Probe the command capability, not the operating system name.
- Prefer Bash built-ins and POSIX options.
- Fail with a clear message when a required utility is missing.
- Do not assume GNU utilities on macOS or BSD utilities on Linux.

```bash
# Detect the command
if ! command -v jq >/dev/null 2>&1; then
  printf 'jq is required\n' >&2
  exit 1
fi

# Probe the capability, not the operating system
if date -d '2020-01-01' >/dev/null 2>&1; then
  printf 'date -d is available\n'
fi
```

## Test matrix

- Run the script under the confirmed minimum Bash and the newest supported Bash.
- Run on Linux with GNU utilities and macOS with BSD utilities.
- Record `bash --version` and `uname -s` in CI logs.
- Run `bash -n` and ShellCheck on every target.
- Do not assume the host shell is the target shell.
