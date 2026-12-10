# Portability

## Target version

Read `version-awareness.md` for the session-start protocol: target detection, the difference between the target and the running shell, and strict and non-strict modes.

macOS provides Bash 3.2.57 at `/bin/bash`. A Homebrew Bash can be newer. `/usr/bin/env bash` selects the first `bash` on `PATH`.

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

Use this matrix with the target from `version-awareness.md`. The matrix lists features introduced after Bash 3.2. Features present in Bash 3.2 are the baseline and are not listed. In non-strict mode, present a newer-version alternative in the format defined there.

| Feature                                 | First Bash | Notes                                   |
| --------------------------------------- | ---------- | --------------------------------------- |
| `declare -A`                            | 4.0        | Associative arrays.                     |
| `mapfile` and `readarray`               | 4.0        | Not present in Bash 3.2.                |
| `globstar`                              | 4.0        | Requires `shopt -s globstar`.           |
| Read from negative array indices        | 4.2        | `${a[-1]}`.                             |
| Assign and unset negative array indices | 4.3        | `a[-1]=x` and `unset 'a[-1]'`.          |
| `wait -n`                               | 4.3        | Wait for the next child.                |
| `local -n` and `declare -n`             | 4.3        | Nameref variables.                      |
| `${var@Q}`                              | 4.4        | Shell-quoted expansion.                 |
| `shopt -s inherit_errexit`              | 4.4        | Command substitutions inherit `-e`.     |
| `EPOCHSECONDS` and `EPOCHREALTIME`      | 5.0        | Built-in epoch time.                    |
| `SRANDOM`                               | 5.1        | Pseudo-random, not from an LCRNG.       |
| `patsub_replacement`                    | 5.2        | `&` expands to the match.               |
| `globskipdots`                          | 5.2        | Skip `.` and `..` in globs.             |
| `printf %Q`                             | 5.2        | Like `%q` with precision.               |
| `${var@k}`                              | 5.2        | Like `@K`, then split into words.       |
| No-fork command substitution            | 5.3        | See the note below.                     |
| `GLOBSORT`                              | 5.3        | Sort order for glob results.            |
| `BASH_MONOSECONDS`                      | 5.3        | Monotonic clock.                        |
| `BASH_TRAPSIG`                          | 5.3        | Signal number inside a trap.            |
| `array_expand_once`                     | 5.3        | Replaces `assoc_expand_once`.           |
| `trap -P`                               | 5.3        | Print the action for each named signal. |
| `source -p PATH`                        | 5.3        | Use a PATH argument.                    |
| `bash_source_fullpath`                  | 5.3        | Full paths in `BASH_SOURCE`.            |

The matrix is not exhaustive. It lists the features introduced after Bash 3.2; the fallback table below gives the Bash 3.2 alternative for every listed feature.

The no-fork command substitution forms are `${ command; }` and `${|command;}`.

## Bash 3.2 fallbacks

| Feature                           | Bash 3.2 fallback                                                                                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Associative arrays                | `case` dispatch or parallel indexed arrays.                                                                        |
| `mapfile` and `readarray`         | Use the `mapfile` fallback below.                                                                                  |
| Read from negative indices        | `${arr[${#arr[@]}-1]}` for contiguous arrays; otherwise track the highest assigned index                           |
| Assign and unset negative indices | For contiguous arrays, compute the index with `${#arr[@]}`; otherwise track the highest assigned index.            |
| `wait -n`                         | Waiting for all children changes semantics; for next-child behavior, poll `jobs -pr` and wait on the returned PID. |
| `local -n`                        | Pass values explicitly. Never use `eval`.                                                                          |
| `${var@Q}`                        | `printf '%q' "$var"`                                                                                               |
| `inherit_errexit`                 | Test the command substitution status explicitly.                                                                   |
| `globstar`                        | Use `find` as a behavioral alternative; it emits a path stream, not a current-shell word list.                     |
| `EPOCHSECONDS`                    | Use `date +%s`.                                                                                                    |
| `EPOCHREALTIME`                   | Use `date +%s` for seconds. For subsecond precision, use `perl -MTime::HiRes=time` or `python3`.                   |
| `SRANDOM`                         | Read from `/dev/urandom` with `od`. `$RANDOM` is not cryptographic.                                                |
| `patsub_replacement`              | Use `sed`, or build the replacement explicitly. `&` is literal before Bash 5.2.                                    |
| `globskipdots`                    | Filter `.` and `..` explicitly in the loop.                                                                        |
| `printf %Q`                       | Use `printf '%q'` and apply precision manually.                                                                    |
| `${var@k}`                        | Not applicable without associative arrays; use the associative array fallback.                                     |
| No-fork command substitution      | Use `$(command)`; it forks.                                                                                        |
| `GLOBSORT`                        | Collect results in an array and sort explicitly.                                                                   |
| `BASH_MONOSECONDS`                | Use `date +%s` (not monotonic), or `perl` or `python3` for a monotonic clock.                                      |
| `BASH_TRAPSIG`                    | Use one handler per signal; the handler identifies the signal.                                                     |
| `array_expand_once`               | Evaluate the subscript once into a variable; avoid side effects.                                                   |
| `trap -P`                         | Use `trap -p` and parse the output.                                                                                |
| `source -p PATH`                  | Use the full path, or set `PATH` for the call.                                                                     |
| `bash_source_fullpath`            | Resolve with `cd -P` and `pwd -P`, or `readlink` where available.                                                  |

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

| Task                     | GNU/Linux                                                    | macOS/BSD                                                                                                          | Portable rule                                                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| In-place edit            | `sed -i`                                                     | `sed -i ''`                                                                                                        | Use a temporary file and `mv`, or `sed -i.bak` and remove the backup.                                                                                                            |
| Date parsing             | `date -d`                                                    | `date -j -f`                                                                                                       | Probe `date -d`. Fall back to `date -j -f`. Fail when neither works.                                                                                                             |
| Resolve path             | `readlink -f` or `realpath`                                  | `readlink -f` on macOS 12.3+; absent before 12.3                                                                   | Use `cd -P` plus `pwd -P` for directories. Avoid file canonicalization when possible.                                                                                            |
| File metadata            | `stat -c`                                                    | `stat -f`                                                                                                          | Probe `stat -c '%a'`. Fall back to `stat -f '%Lp'`.                                                                                                                              |
| PCRE grep                | `grep -P`                                                    | Not available                                                                                                      | Use `grep -E` or `perl`.                                                                                                                                                         |
| Temporary file           | `mktemp`                                                     | `mktemp` needs a template                                                                                          | `mktemp "${TMPDIR:-/tmp}/name.XXXXXX"`                                                                                                                                           |
| Long options             | GNU `getopt`                                                 | BSD `getopt` has no long options                                                                                   | Use `getopts` for short options. Parse long options manually.                                                                                                                    |
| Locking                  | `flock`                                                      | Not available on macOS; FreeBSD 15 ships flock                                                                     | Use a `mkdir` lock with a stale-lock policy.                                                                                                                                     |
| Timeout                  | `timeout`                                                    | Not available on macOS; FreeBSD 10.3+ ships timeout                                                                | Use `gtimeout` when installed, or a watchdog. `setsid` adds group cleanup; stock macOS lacks it.                                                                                 |
| Empty `xargs` input      | `xargs -r`                                                   | `xargs -r` is accepted as a no-op for GNU compatibility; BSD xargs already skips the utility on empty input.       | Use `find ... -exec ... +`, or check that input exists.                                                                                                                          |
| Awk portability          | GNU `gawk` extensions                                        | BSD awk lacks `gawk` extensions                                                                                    | Use POSIX awk. Avoid `gensub`, `asort`, `asorti`, `FPAT`, `BEGINFILE`, `ENDFILE`, `strtonum`, and `--csv`. Probe `awk --version` or `awk -W version` when a feature is required. |
| JSON processing          | Not part of the base OS                                      | Not part of the base OS                                                                                            | Require `jq` explicitly. Use `jq -e` for exit status. Pin the version. Avoid it in minimal environments.                                                                         |
| HTTP requests            | `curl` 7.76+ has `--fail-with-body`                          | macOS curl may be older                                                                                            | Use `curl --fail --show-error --silent`. Probe `--fail-with-body` (7.76+), `--retry-all-errors` (7.71+), and `--json` (7.82+). Do not assume the newest version.                 |
| File search              | GNU `find` has `-printf`, `-maxdepth`, `-delete`, `-newermt` | macOS/FreeBSD `find` has `-maxdepth`, `-delete`, and `-newermt`; only `-printf` is absent from macOS `find`        | Use POSIX `find`. Use `-exec ... +`. Avoid GNU-only options.                                                                                                                     |
| Sorting                  | GNU `sort` has `-V`, `-h`, `--parallel`                      | BSD/macOS `sort` supports `-h` and `-V`; `--parallel` is not in FreeBSD sort and is build-dependent in Apple sort. | Use POSIX `sort`. Use `sort -n` for numbers. Avoid GNU-only flags.                                                                                                               |
| Base64 encoding          | GNU `base64` uses `-w 0`                                     | BSD `base64` does not wrap by default                                                                              | Use `tr -d` to remove newlines from `base64` output.                                                                                                                             |
| SHA-256 checksums        | GNU `sha256sum`                                              | macOS uses `shasum -a 256`                                                                                         | Probe `sha256sum`. Fall back to `shasum -a 256`.                                                                                                                                 |
| Archive creation         | GNU tar                                                      | bsdtar                                                                                                             | Use POSIX `tar` options. Avoid GNU-only long options.                                                                                                                            |
| Cryptographic operations | OpenSSL 1.1.1 and 3.x differ                                 | macOS ships LibreSSL; subcommands differ from OpenSSL 1.1.1 and 3.x                                                | Probe the subcommand and version. Prefer a dedicated tool when possible.                                                                                                         |

For development tools such as ShellCheck, shfmt, BATS, and pre-commit, see `tooling.md`.

Use `sed -E`, not `sed -r`, for extended regular expressions.

```bash
# Good
sed -E 's/(a|b)/c/'

# Bad: non-POSIX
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
- Do not assume the host shell is the target shell.

For CI wiring, version recording, and the lint and syntax commands, see `tooling.md`.
