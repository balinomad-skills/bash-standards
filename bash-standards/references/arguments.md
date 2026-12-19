# Argument parsing

## General rules

- Parse all options before any side effect.
- Validate all option values before any side effect.
- Never ignore an unknown option.
- Never use `eval` to parse or apply an option.
- Forward remaining operands with `"$@"`.

## Short options

Use the `getopts` built-in for short options.

- Start the option string with `:` to suppress the default diagnostics.
- Handle `:` for a missing option argument.
- Handle `?` for an unknown option.
- Read the option argument from `OPTARG`.
- Remove parsed options with `shift "$((OPTIND - 1))"`.
- Reset `OPTIND=1` before a fresh parse.
- Do not use `OPTARG` after the loop.
- Do not reset `OPTIND` inside the loop.

```bash
usage() {
  printf 'usage: %s [-hv] [-o FILE] [--] ARG...\n' "${0##*/}"
}

die_usage() {
  printf 'error: %s\n' "$1" >&2
  usage >&2
  exit 2
}

output=
verbose=0

while getopts ':hvo:' opt; do
  case "${opt}" in
    h) usage; exit 0 ;;
    v) verbose=1 ;;
    o) output=${OPTARG} ;;
    :) die_usage "option -${OPTARG} requires an argument" ;;
    \?) die_usage "unknown option: -${OPTARG}" ;;
  esac
done
shift "$((OPTIND - 1))"
```

```bash
# Bad: OPTARG is only valid inside the getopts loop
while getopts ':o:' opt; do
  output=${OPTARG}
done
printf '%s\n' "${OPTARG}"

# Bad: resetting OPTIND inside the loop restarts parsing
while getopts ':o:' opt; do
  OPTIND=1
done
```

- `getopts` supports bundled options such as `-hv`.
- `getopts` supports an attached option argument such as `-ofile`.
- `getopts` stops at the first operand or at `--`.
- Treat `-` as an operand, not as an option.

Reset `OPTIND` before a fresh parse:

```bash
OPTIND=1
while getopts ':v' opt; do
  case "${opt}" in
    v) verbose=1 ;;
    \?) die_usage "unknown option: -${OPTARG}" ;;
  esac
done
```

## Long options

Parse long options with a manual `case` loop. The same loop accepts short aliases.

- Do not use external `getopt` for long options. GNU and BSD `getopt` differ.
- Support `--name=value`.
- Support `--name value`.
- Treat `--` as the end of options.
- Reject an unknown `--name` with exit 2.
- Treat a lone `-` as an operand.
- Do not abbreviate long option names.

```bash
VERSION=${VERSION:-1.0.0}
verbose=0
output=

while (($#)); do
  case "$1" in
    -h|--help)
      usage
      exit 0
      ;;
    --version)
      printf '%s\n' "${VERSION}"
      exit 0
      ;;
    -v|--verbose)
      verbose=1
      shift
      ;;
    -o|--output)
      (($# >= 2)) || die_usage "option $1 requires an argument"
      [[ -n ${2:-} ]] || die_usage "option $1 requires a non-empty value"
      output=$2
      shift 2
      ;;
    --output=*)
      output=${1#*=}
      [[ -n ${output} ]] || die_usage 'option --output requires a value'
      shift
      ;;
    --)
      shift
      break
      ;;
    -?*)
      die_usage "unknown option: $1"
      ;;
    *)
      break
      ;;
  esac
done
```

- Prefer one parser style for a script.
- Use `getopts` only when the script accepts short options only.
- Use one manual `while`/`case` loop when the script accepts both short and long options.
- A manual loop can parse short and long names, but it does not split bundled short options.
- Do not combine `getopts` with a separate long-option pass.

## Help and version

- Define `usage` once.
- Write the synopsis to STDOUT in `usage`.
- Call `usage >&2` on a usage error.
- Handle `--help` and `-h` before required operands.
- Write help to STDOUT and exit 0.
- Handle `--version` before required operands.
- Write one version line to STDOUT and exit 0.
- Read the version from a variable.
- Do not call `git` or the network at runtime for the version.

```bash
# Bad: queries git at runtime
VERSION=$(git describe --tags)

# Good: reads a declared value
readonly VERSION="1.2.3"
```

- Do not print the full help text on a usage error.
- Print the error and the usage synopsis on STDERR.

## Usage errors

- Use exit 2 for a CLI usage error.
- Use exit 2 for an unknown option.
- Use exit 2 for a missing option argument.
- Use exit 2 for a missing required operand.
- Use exit 2 for an invalid option value.
- Use exit 2 for misuse of a shell built-in or an invalid dispatch.
- Do not use exit 1 for a usage error.
- Do not run the main action after a usage error.

## Operands and subcommands

- Parse global options first.
- Treat the first remaining word as the subcommand when the script defines subcommands.
- Remove the subcommand with `shift`.
- Parse subcommand options with a separate parser.
- Do not parse subcommand options in the global parser.
- Keep the remaining operands in `"$@"`.
- Include `[--]` in the usage synopsis when the script accepts operands.
- Do not pass the `--` separator to the main action.

Parse global options, then dispatch on the first operand. This example uses the `usage` and `die_usage` functions defined in the Short options section:

```bash
# Global options are parsed and shifted before this block.
subcommand=${1:-}
(($#)) || die_usage 'missing command'
shift
case "${subcommand}" in
  run) parse_run_args "$@" ;;
  check) parse_check_args "$@" ;;
  *) die_usage "unknown command: ${subcommand}" ;;
esac
```

## Validation

- Validate option values after parsing.
- Validate required operands after options.
- Reject an empty value when the option requires a value.
- Use a `case` statement for an enumerated value.
- Use an arithmetic test for a numeric range.
- Quote every option value.
- Do not pass an unvalidated option value to another command.

Validate values after parsing:

```bash
mode=${mode:-}

case "${mode}" in
  fast|safe|dry) ;;
  *) die_usage "invalid mode: ${mode}" ;;
esac

count=${count:-}
[[ -n ${count} ]] || die_usage 'option --count is required'
if ! [[ ${count} =~ ^[0-9]+$ ]]; then
  die_usage "count must be numeric: ${count}"
fi
if (( 10#${count} < 1 )); then
  die_usage "count must be at least 1: ${count}"
fi
```
