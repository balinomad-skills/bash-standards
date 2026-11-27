# Security

## Input validation

Validate every external input — command-line arguments, environment variables,
file contents, API responses — before using it in any command or assignment.

```bash
parse_args() {
  local port="${1:-}"

  if [[ -z "${port}" ]]; then
    err "usage: ${0##*/} <port>"
    exit 2
  fi
  if ! [[ "${port}" =~ ^[0-9]+$ ]]; then
    err "port must be a positive integer, got: ${port}"
    exit 2
  fi
  if (( port < 1 || port > 65535 )); then
    err "port out of range (1–65535): ${port}"
    exit 2
  fi

  readonly PORT="${port}"
}
```

For required environment variables, use the `:?` expansion to fail fast with a
descriptive message if the variable is unset or empty:

```bash
: "${DATABASE_URL:?DATABASE_URL must be set}"
: "${AWS_REGION:?AWS_REGION must be set}"
: "${API_KEY:?API_KEY must be set — do not hardcode it}"
```

## eval is forbidden

`eval` executes an arbitrary string as a shell command. Any input that reaches
`eval` can run arbitrary code. There is no safe use of `eval` with external
data.

```bash
# Forbidden — attacker-controlled $user_input becomes a shell command
eval "process_${user_input}"

# Safe alternative — explicit dispatch table
declare -A dispatch=(
  [start]=start_service
  [stop]=stop_service
  [status]=show_status
)

cmd="${dispatch[${user_input}]:-}"
if [[ -z "${cmd}" ]]; then
  err "unknown command: ${user_input}"
  exit 2
fi
"${cmd}"
```

## Secrets and credentials

Never hardcode passwords, API keys, tokens, or private certificates in a
script. Never log them, even partially or in debug output.

```bash
# Forbidden
readonly API_KEY="sk-abc123xyz"
readonly DB_PASSWORD="hunter2"

# Right — read from environment, fail fast if missing
readonly API_KEY="${API_KEY:?API_KEY environment variable is required}"

# Right — read from a secrets file (must be mode 0600, owned by the process user)
DB_PASSWORD=$(< /run/secrets/db_password)
readonly DB_PASSWORD
```

In log output, mask values rather than printing them:

```bash
# Bad
info "connecting with key: ${API_KEY}"

# Good
info "connecting with key: ${API_KEY:0:4}…[redacted]"
```

## Temporary files

Always create temporary files and directories with `mktemp`. Always register
cleanup with `trap … EXIT` immediately after creation — never rely on the
caller to clean up.

```bash
TMP_DIR=$(mktemp -d)
readonly TMP_DIR
TMP_FILE=$(mktemp)
readonly TMP_FILE

cleanup() {
  rm -rf "${TMP_DIR}"
  rm -f  "${TMP_FILE}"
}
trap cleanup EXIT
```

Never construct a temp path manually — the pattern is a race condition and
produces a predictable, attackable filename:

```bash
# Forbidden
TMP="/tmp/myapp.$$"
TMP="/tmp/myapp-$(date +%s)"
```

Set restrictive permissions immediately after creation if the temp file will
hold sensitive data:

```bash
TMP_FILE=$(mktemp)
chmod 600 "${TMP_FILE}"
```

## Glob safety

Prefix glob patterns with `./` to prevent filenames beginning with `-` from
being treated as flags:

```bash
# Dangerous — a file named '-rf' causes 'rm -v -rf'
rm -v *

# Safe
rm -v ./*

# Also safe — '--' signals end of options
rm -v -- *
```

## SUID / SGID

SUID and SGID are forbidden on shell scripts. Use `sudo` with a sudoers rule
to grant specific elevated commands. Never run a script as root unless the
entire task requires it.

## File permissions

Scripts must not be world-writable:

```bash
chmod 755 script.sh      # executable by all, writable only by owner
chmod 700 private.sh     # readable and executable by owner only
```

Library files must not be executable:

```bash
chmod 644 lib/utils.sh
```

## Command injection

Never concatenate unvalidated input into a command string. Pass values as
arguments using proper quoting, and use `--` to signal end-of-options where
the command supports it:

```bash
# Dangerous — "${filename}" could contain spaces, semicolons, or $()
rm "${filename}"   # mostly safe with quotes, but…
rm -- "${filename}"   # explicitly safe — '--' prevents '-rf' as a filename

# Dangerous — constructing command strings from input
cmd="process_${user_input}_file"
$cmd   # executes whatever the user injected

# Safe — validated dispatch only
if [[ "${mode}" =~ ^(fast|safe|dry)$ ]]; then
  "process_${mode}_file"
fi
```
