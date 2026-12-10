# Version awareness

## Coverage

This skill covers Bash 3.2 through Bash 5.3.20. The confirmed target controls feature choice. A target outside this range is outside the skill's coverage. State the limit and ask before proceeding.

## Session-start protocol

Run Part 1 once at the start of a session. Apply Part 2 for the rest of the session.

### Part 1: initialization

#### Step 1: Detect the target Bash version

Scan the available sources in this order:

| Source                  | What to read                                                           |
| ----------------------- | ---------------------------------------------------------------------- |
| Explicit user statement | The minimum version the user states.                                   |
| Project documentation   | README, CONTRIBUTING, support policy, or `docs/`.                      |
| CI matrix               | The Bash versions in the workflow.                                     |
| Container base image    | The Bash version installed in the image.                               |
| `.tool-versions`        | The `bash` entry.                                                      |
| `mise.toml`             | The `bash` tool version.                                               |
| `asdf`                  | `.tool-versions` or `.asdf/`.                                          |
| Package manifest        | The pinned `bash` package in `apk`, `apt`, `brew`, `dnf`, or `pacman`. |

Use the first source that states a target. If two sources conflict, report both and ask which takes precedence.

`BASH_VERSION` and `BASH_VERSINFO` identify the running shell. They do not define the target. A shebang selects an interpreter. It does not enforce a version. The platform-shipped Bash is a signal, not a target unless the deployment uses it. See `portability.md` for platform-specific versions.

#### Step 2: Announce the target

Announce the confirmed version and its source before producing code:

> `[source]`: Bash `[version]` detected.

If no target is detected, ask:

> No Bash version detected. What is the minimum target version?

If the user asks for guidance, list versions with trade-offs. Do not assume a default. Wait for the answer before producing code.

#### Step 3: Confirm the mode

The default is non-strict.

- **Non-strict**: write code that runs on the confirmed target. When a newer Bash version enables a meaningfully better solution, present the alternative in a separate block. The primary solution always runs on the target.
- **Strict**: stay within the confirmed target. Do not suggest code that requires a higher version. Use strict when the deployment environment locks the version or the user requests it.

"Meaningfully better" means a genuine improvement in correctness, safety, performance, or clarity, not a cosmetic difference. Examples: `mapfile` (4.0), `wait -n` (4.3), `local -n` (4.3), `${var@Q}` (4.4), `EPOCHSECONDS` (5.0), `SRANDOM` (5.1), `patsub_replacement` (5.2), and `${ command; }` (5.3).

Announce the settings:

> Bash `[version]` · `[strict|non-strict]`

The user may override the version or the mode at any time. Announce the change before continuing.

### Part 2: continuous rules

#### Rule 1: mode behaviour

In non-strict mode, use this format when a newer version enables a better solution:

**Compatible (Bash `<floor>`):**

```bash
# code that runs on the target
```

**Newer alternative (Bash `<version>`+):**

```bash
# code that requires the newer version
```

`Requires: Bash <version>+.`

The primary solution must run on the confirmed target. The alternative is optional. Do not present an alternative for a cosmetic difference.

In strict mode, produce only the compatible solution. Use the feature matrix in `portability.md` to choose a feature that runs on the target.

#### Rule 2: runtime guard

Before the first version-specific feature, call `require_bash` from `portability.md`. The guard checks the running shell. It does not replace target detection. A script can run on a newer shell than its target. The guard protects the runtime.

#### Rule 3: session override

The user may change the target or the mode at any time. Examples:

- "Target Bash 4.3."
- "Switch to strict."
- "Non-strict, Bash 5.1 target."

Announce the change before continuing:

> `Version: Bash [version] (session override). Mode: [strict|non-strict].`

#### Rule 4: late-arriving files

If a project file arrives after the initial protocol, scan it for version signals. If it conflicts with the established target or mode:

1. Halt analysis.
2. Announce the conflict.
3. Ask which state takes precedence.

Do not silently change the target or mode.
