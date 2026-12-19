# Naming conventions

## Functions

Use `snake_case`. Start names with a verb that describes what the function does. Prefix boolean-style functions with `is_`, `has_`, or `can_`.

```bash
# Good
parse_args()       { … }
create_temp_dir()  { … }
validate_input()   { … }
is_installed()     { … }   # returns 0 for true, non-zero for false
has_permission()   { … }
can_connect()      { … }

# Bad
args()             { … }   # noun only: ambiguous intent
ParseArgs()        { … }   # wrong case
process()          { … }   # too generic to be meaningful
```

## Variables

Local function variables: `snake_case` (lowercase). Script-level and global variables: `UPPER_SNAKE_CASE`.

```bash
readonly CONFIG_DIR="/etc/myapp"      # global constant: UPPER_SNAKE_CASE

process_file() {
  local file_path="$1"               # local: snake_case
  local file_name
  file_name=$(basename "${file_path}")
  echo "${file_name}"
}
```

Never reuse a variable name for a different purpose within the same scope. Never overwrite or repurpose environment variables or special shell variables: `PATH`, `HOME`, `USER`, `SHELL`, `IFS`, `PS1`, `SECONDS`, `RANDOM`, `PIPESTATUS`, `LINENO`, `FUNCNAME`, `BASH_SOURCE`. Extending `PATH` with a prefix is allowed.

```bash
# Bad: 'target' means two different things
target="/etc/myapp"
target=$(find "${target}" -name '*.conf')

# Bad: overwrites PATH for every child command
PATH="/opt/tool/bin"

# Good: distinct names and an extended PATH
config_dir="/etc/myapp"
config_files=$(find "${config_dir}" -name '*.conf')
PATH="/opt/tool/bin:${PATH}"
```

## Constants

Declare constants with `readonly` (or `declare -r`) immediately after the strict mode block. For constants whose value requires a subshell, declare and assign on separate lines to preserve exit status under `set -e`:

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" || exit 1; pwd)"
readonly SCRIPT_DIR
readonly LOG_FILE="/var/log/myapp.log"
readonly TIMEOUT=30          # seconds before aborting the connection attempt
readonly MAX_RETRIES=3
```

Use named constants for every magic number. A bare `sleep 300` or `(( count > 47 ))` is a maintenance hazard.

```bash
# Bad
sleep 300

# Good
readonly RATE_LIMIT_WINDOW=300   # API allows 1 call per 5 minutes
sleep "${RATE_LIMIT_WINDOW}"
```

## Library namespacing

Prefix script-global variables in library files with an underscore and the library name, as in `_DB_HOST`. A library file is a `.sh` file that another script sources. Prefix library functions with the library name, as in `db_connect`.

```bash
# lib/db.sh
_DB_HOST=""
_DB_PORT=5432

db_connect()    { … }
db_disconnect() { … }
```

## Source file names

Executables: no extension, or `.sh` if a build rule renames it. Libraries (sourced but not executed directly): `.sh` extension, not executable (`chmod -x lib/utils.sh`).

Use `snake_case` for all file names. Avoid spaces and uppercase in file names.

```text
Good:
  deploy_prod.sh
  parse_config.sh

Bad:
  Deploy-Prod.sh
  parse config.sh
```
