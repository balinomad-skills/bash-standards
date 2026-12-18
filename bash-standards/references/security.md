# Security

## Input validation

Validate every external input (command-line arguments, environment variables, file contents, API responses) before using it in any command or assignment.

```bash
parse_args() {
  local port="${1:-}"

  if [[ -z "${port}" ]]; then
    err "usage: ${0##*/} <port>"
    exit 2
  fi
  if ! [[ "${port}" =~ ^[0-9]{1,5}$ ]]; then
    err "port must be a positive integer, got: ${port}"
    exit 2
  fi
  if (( 10#${port} < 1 || 10#${port} > 65535 )); then
    err "port out of range (1–65535): ${port}"
    exit 2
  fi

  PORT="${port}"
}
```

For required environment variables, use the `:?` expansion. The expansion fails fast with a descriptive message if the variable is unset or empty:

```bash
: "${DATABASE_URL:?DATABASE_URL must be set}"
: "${AWS_REGION:?AWS_REGION must be set}"
: "${API_KEY:?API_KEY must be set; do not hardcode it}"
```

## eval risk

`eval` concatenates its arguments and parses the result as a new shell command. Any input that reaches `eval` can run arbitrary code. The always-apply rule in `SKILL.md` prohibits external or unvalidated input.

```bash
# Forbidden: attacker-controlled $user_input becomes a shell command
eval "process_${user_input}"

# Safe alternative: explicit dispatch
case "${user_input}" in
  start) start_service ;;
  stop) stop_service ;;
  status) show_status ;;
  *)
    err "unknown command: ${user_input}"
    exit 2
    ;;
esac
```

## Network calls

Bound every network call with a connection timeout and a total timeout. Reject HTTP error responses and plaintext redirects:

```bash
curl \
  --fail \
  --silent \
  --show-error \
  --location \
  --proto '=https' \
  --proto-redir '=https' \
  --connect-timeout 5 \
  --max-time 30 \
  --retry 3 \
  --retry-max-time 60 \
  --output "${archive}" \
  "${url}"
```

- `--fail` returns an error for HTTP 400 and above. Authentication responses 401 and 407 can bypass `--fail`; check them separately. Use `--fail-with-body` (curl 7.76.0 or later) only when the error body is required.
- `--connect-timeout` bounds DNS, TCP, and TLS setup. `--max-time` bounds the whole transfer.
- Apply `--retry` only to idempotent requests. Never add `--retry-all-errors` (curl 7.71.0 or later) to a request that can create or modify state.
- Keep TLS certificate verification enabled. Never use `--insecure` or `-k`. Use `--cacert` for a private CA.
- `--proto '=https'` and `--proto-redir '=https'` reject plaintext HTTP, including redirects. `--proto-redir` is documented as curl 7.21.0 or later; the curl.1 shipped in 7.21.0 says 7.20.2, so treat 7.20.2 as the floor.
- Never put a secret in a URL. Query strings appear in proxy logs and server logs.

Never pipe downloaded content to a shell:

```bash
# Forbidden
curl -fsSL https://example.com/install.sh | bash
```

Download to a file in a private directory, verify a pinned checksum or signature, then execute:

```bash
TMP_DIR="$(mktemp -d)"
readonly TMP_DIR
installer="${TMP_DIR}/installer"
actual="$(sha256sum "${installer}" | awk '{print $1}')"
if [[ "${actual}" != "${expected_sha256}" ]]; then
  err "checksum mismatch for ${installer}"
  exit 1
fi
bash "${installer}"
```

Add `TMP_DIR` to the cleanup trap in `error-handling.md`. A private directory stops another user from replacing the file between verification and execution.

`sha256sum` is GNU coreutils. Use `shasum -a 256` on macOS.

Bound commands that do not provide their own timeout. `--kill-after` requires GNU coreutils 8.5 or later; macOS has no stock `timeout`.

```bash
timeout --signal=TERM --kill-after=5s 30s command || {
  status=$?
  err "command failed or timed out with status ${status}"
  exit "${status}"
}
```

## Secrets and credentials

A hardcoded credential is readable by anyone who can read the script. Never log credentials, even partially or in debug output.

```bash
# Forbidden
readonly API_KEY="sk-abc123xyz"
readonly DB_PASSWORD="hunter2"

# Right: read from environment when the threat model allows it
readonly API_KEY="${API_KEY:?API_KEY environment variable is required}"
export -n API_KEY  # keep the secret out of child processes

# Right: read from a secrets file (must be mode 0600, owned by the process user)
DB_PASSWORD=$(< /run/secrets/db_password)
readonly DB_PASSWORD
```

In log output, mask values rather than printing them:

```bash
# Bad
info "connecting with key: ${API_KEY}"

# Good
info "connecting with key: [redacted]"
```

### Process exposure

Command-line arguments are visible in `ps` and `/proc/<pid>/cmdline`. Environment variables are visible in `/proc/<pid>/environ`. `set -x` prints expanded arguments to STDERR. Process substitution exposes data through a file descriptor that another process with the same user can read.

```bash
# Forbidden: the token appears in argv and /proc/<pid>/cmdline
curl --header "Authorization: Bearer ${TOKEN}" https://api.example.com

# Forbidden: xtrace prints the token
set -x
curl --header "Authorization: Bearer ${TOKEN}" https://api.example.com
set +x

# Forbidden: process substitution exposes the secret through a file descriptor
command --password <(printf '%s' "${PASSWORD}")
```

Do not enable xtrace in a script that handles secrets. Do not export a secret unless a child process requires it.

### Secret files and file descriptors

Create secret files with mode 0600 in a directory with mode 0700. Read the secret from a file descriptor so it never appears in argv or the environment:

```bash
exec 3< /run/secrets/api_token
IFS= read -r API_TOKEN <&3 || [[ -n "${API_TOKEN}" ]]
exec 3<&-
readonly API_TOKEN
```

Pass a secret on stdin when the command supports it:

```bash
printf '%s\n' "${API_TOKEN}" | command --password-stdin
```

### curl secrets

Read secrets from a config file or a header file. Both files must be mode 0600. `--header @file` requires curl 7.55.0 or later:

```bash
# Header file: /run/secrets/api_headers, mode 0600
# Authorization: Bearer <token>
curl --header @/run/secrets/api_headers https://api.example.com

# Config file: /run/secrets/curlrc, mode 0600
# header = "Authorization: Bearer <token>"
curl --config /run/secrets/curlrc https://api.example.com
```

Never combine a secret header with `--location` unless every redirect target is trusted. curl does not forward `Authorization` or `Cookie` to another origin, but other custom headers are sent to every host. Never use `--location-trusted` with secrets.

## Environment and privilege hardening

Do not trust inherited environment variables for security decisions. Start privileged or security-sensitive scripts with a clean environment:

```bash
/usr/bin/env -i \
  PATH='/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin' \
  ./script.sh
```

Bash expands `BASH_ENV` before a non-interactive script runs. An inherited `BASH_ENV` can execute code before the first line of the script. In POSIX mode, an interactive shell reads `ENV` with the same effect. Unsetting either variable inside the script does not undo startup processing. Use a clean environment or a sudoers `env_reset` policy.

Never include `.`, an empty entry, or a directory writable by an untrusted user in `PATH`. Never resolve a privileged command through an inherited `PATH`. Use an absolute path or a fixed `PATH` in a subshell:

```bash
(
  PATH='/usr/sbin:/usr/bin:/sbin:/bin'
  export PATH
  systemctl restart myapp
)
```

Unset `CDPATH` before the first `cd`. An inherited value can change the target directory and print the resolved path:

```bash
unset CDPATH
cd -- "${target_dir}" || {
  err "cannot cd to ${target_dir}"
  exit 1
}
```

Bash resets `IFS` at startup. Sourced code can change it. Use `IFS=...` only as a command prefix; never assign it globally.

Unset `LD_PRELOAD` and `LD_LIBRARY_PATH` before running external commands. They can inject code into every dynamically linked child. Unsetting them inside the script protects later children only. The current Bash process already started, so the loader read them before the script began. Start a privileged script with a clean environment:

```bash
unset LD_PRELOAD LD_LIBRARY_PATH
```

Set `LC_ALL=C` for byte-oriented parsing and `TZ=UTC` for timestamps. Apply them to the command, not globally, unless deterministic behavior is required everywhere:

```bash
LC_ALL=C sort --unique file
TZ=UTC date +'%Y-%m-%dT%H:%M:%SZ'
```

Set `TMPDIR` to a trusted directory and use it in the `mktemp` template. Without a template, macOS `mktemp` ignores `TMPDIR`. Never use an inherited `TMPDIR` in a privileged script:

```bash
export TMPDIR='/tmp'
TMP_DIR="$(mktemp -d "${TMPDIR}/myapp.XXXXXX")"
readonly TMP_DIR
```

Set `umask 077` before creating secrets or private files:

```bash
umask 077
```

Check `EUID`, not `UID` or `$USER`, before privileged operations:

```bash
if (( EUID != 0 )); then
  err "must run as root"
  exit 1
fi
```

Use `sudo -n` for non-interactive elevation. It fails instead of prompting. Permit only the required command in sudoers:

```bash
sudo -n /usr/local/bin/restart-service
```

Never use `HOME`, `USER`, `LOGNAME`, `PWD`, `SHELL`, or `HOSTNAME` for authorization or for constructing a privileged path. For an unprivileged per-user state directory, `${HOME}` is acceptable. Resolve identity with `id -un` and the working directory with `pwd -P`:

```bash
user="$(/usr/bin/id -un)"
cwd="$(pwd -P)"
```

## Temporary files

Always create temporary files and directories with `mktemp`. Never rely on the caller to clean up.

```bash
TMP_DIR=$(mktemp -d)
readonly TMP_DIR
TMP_FILE=$(mktemp)
readonly TMP_FILE
```

Register cleanup with `trap … EXIT` immediately after creation. Use the idempotent cleanup pattern in `error-handling.md`; it preserves the exit status and is safe to run from both a signal handler and the `EXIT` trap.

A manually constructed temporary path is a race condition and produces a predictable, attackable filename. Never construct a temporary path manually:

```bash
# Forbidden
TMP="/tmp/myapp.$$"
TMP="/tmp/myapp-$(date +%s)"
```

Set restrictive permissions immediately after creation if the temporary file will hold sensitive data:

```bash
TMP_FILE=$(mktemp)
chmod 600 "${TMP_FILE}"
```

## Glob safety

A filename beginning with `-` can be read as a flag. Prefix glob patterns with `./` to prevent this:

```bash
# Dangerous: a file named '-rf' causes 'rm -v -rf'
rm -v *

# Safe
rm -v ./*

# Also safe: '--' signals end of options
rm -v -- *
```

## SUID / SGID

Never set SUID or SGID on a shell script. Use `sudo` with a sudoers rule to grant specific elevated commands. Never run a script as root unless the entire task requires it.

```bash
# Forbidden: SUID and SGID on a shell script
chmod u+s script.sh
chmod g+s script.sh

# Wrong unless the whole script requires root:
# the entire script runs with root privileges
sudo ./deploy.sh

# Right: run the main script as its service user and elevate one binary
# sudoers: myapp ALL=(root) NOPASSWD: /usr/local/bin/restart-service
sudo /usr/local/bin/restart-service
```

When you elevate a single command, use a compiled binary or a root-owned fixed wrapper, not a script the caller can modify.

## File permissions

Never make a script world-writable:

```bash
chmod 755 script.sh      # executable by all, writable only by owner
chmod 700 private.sh     # readable and executable by owner only
```

Never make a library file executable:

```bash
chmod 644 lib/utils.sh
```

## Command injection

Never concatenate unvalidated input into a command string. Pass values as arguments, quote them correctly, and use `--` to signal end-of-options where the command supports it:

```bash
# Quoting prevents word splitting and pathname expansion of the value.
# Expansion does not re-parse the value as code, so ';' and '$()' in it stay literal, quoted or not.
# Quoting does not stop option parsing: a value such as '-rf' is still read as an option.
rm "${filename}"

# '--' ends option parsing, so rm reads '-rf' as a filename
rm -- "${filename}"

# Dangerous: constructing command strings from input
cmd="process_${user_input}_file"
$cmd   # executes an attacker-chosen command name; does not re-parse shell metacharacters

# Safe: validated dispatch only
if [[ "${mode}" =~ ^(fast|safe|dry)$ ]]; then
  "process_${mode}_file"
fi
```
