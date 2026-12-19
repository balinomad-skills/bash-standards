# Tooling

This file owns tool selection, default tools, common alternatives, installation, pin sources, and CI integration. For test design, see `testing.md`. For runtime utility portability, see `portability.md`. For target Bash version detection, see `version-awareness.md`.

## Project tools first

Use the project's existing tool for each role: formatter, linter, test framework, and hook manager. Do not replace a working tool or install a second tool for the same role. Pin every tool to a reviewed version and use the same pin sources locally and in CI.

If the project has no tool for a role, use the default in the table below. If the existing tool cannot meet the target, for example because it does not support Bash 3.2, state the gap and offer the default as an option.

The table lists default tools; it is not a mandatory stack. The per-tool sections below apply when the project uses that tool. `bash -n` is a shell invocation option (noexec) that parses without executing; it is not a replacement for a linter. BATS helper libraries belong to the BATS toolchain. Utility dependencies such as `awk`, `jq`, `curl`, and `sed` are covered in `portability.md`.

## Default tools

Use this table when the project has no tool for a role. `Requires` lists the additional runtime the default tool needs. `None` means the tool is a standalone binary. `Install reference` gives the exact package, hook, or repository reference the skill recommends. CI-specific installers are in the BATS and CI sections. `Tool version` gives the version of the default tool that reference installs. The install reference and the tool version are separate because a hook or repository can have its own release number.

The ShellCheck hook runs in Docker. The `Requires` value describes ShellCheck itself. These are defaults. Use the project's existing tool when it has one.

| Role           | Default tool | Requires  | Install reference                         | Tool version |
| -------------- | ------------ | --------- | ----------------------------------------- | ------------ |
| Formatter      | shfmt        | None      | `mvdan/sh` `v3.15.0`                      | `3.15.0`     |
| Linter         | ShellCheck   | None      | `koalaman/shellcheck-precommit` `v0.12.0` | `0.12.0`     |
| Test framework | BATS core    | Bash 3.2+ | `bats-core/bats-core` `v1.14.0`           | `v1.14.0`    |
| Hook manager   | pre-commit   | Python    | `pre-commit==4.7.0`                       | `4.7.0`      |

## Common alternatives

The table is illustrative, not exhaustive. Use the project's existing tool when it has one. The default column is the skill's choice for a project with no tool for that role.

| Role            | Default        | Common alternatives                                      | Notes                                                                                  |
| --------------- | -------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Formatter       | shfmt          | The project's formatter                                  | The project's choice takes precedence.                                                 |
| Linter          | ShellCheck     | `checkbashisms`, `shellharden`, `bashate`                | `checkbashisms` for POSIX portability; `shellharden` for quoting; `bashate` for style. |
| Test framework  | BATS           | `shellspec`, `shunit2`                                   | BATS is the default.                                                                   |
| Hook manager    | pre-commit     | `lefthook`, `husky`, `overcommit`                        | The project's choice takes precedence.                                                 |
| Coverage        | none           | `bashcov`, `kcov`                                        | Optional.                                                                              |
| BATS helpers    | none           | `bats-support`, `bats-assert`, `bats-file`, `bats-detik` | Part of the BATS toolchain.                                                            |
| CI system       | GitHub Actions | GitLab CI, CircleCI, Jenkins                             | Use the project's CI system.                                                           |
| Version manager | none           | `asdf`, `mise`                                           | See `version-awareness.md` for target detection.                                       |

## ShellCheck

ShellCheck is the default static analyzer. If the project uses ShellCheck, run it on every script before committing and resolve every finding at warning level or above. The hook sets `--severity=warning` for this reason; style-only findings are optional. If the project uses another linter, apply the same rule.

```bash
shellcheck script.sh
shellcheck -x script.sh              # follow 'source' directives
shellcheck --severity=warning *.sh   # warning and above only
```

Commit a `.shellcheckrc` at the repository root so local and CI runs use the same shell and source paths:

```ini
shell=bash
external-sources=true
source-path=SCRIPTDIR
```

Set severity on the command line. `.shellcheckrc` does not set `--severity`.

ShellCheck parses BATS files. BATS support was added in ShellCheck 0.7.0, and 0.12.0 adds BATS-specific fixes (SC2218). Lint the sourced functions in their `.sh` files; keep `.bats` files in the ShellCheck hook.

When you must suppress a specific check, explain why in the same line:

```bash
# shellcheck disable=SC2086  # intentional splitting of a space-separated list
printf '%s\n' ${list}
```

Never use `# shellcheck disable` as a way to silence warnings you do not understand. If ShellCheck fires on code that looks correct, read the linked wiki page. Treat the finding as real until you prove otherwise.

```bash
# Bad: suppression with no reason
# shellcheck disable=SC2034
config_value='read by the caller'

# Good: reason on the same line
# shellcheck disable=SC2034  # read by the caller after sourcing
config_value='read by the caller'
```

## Formatting with shfmt

shfmt is the default formatter. If the project uses shfmt, run it in check mode before committing and keep local and CI settings in `.editorconfig`. If the project uses another formatter, use its check mode and keep the same local and CI settings.

```ini
[*.sh]
indent_style = space
indent_size = 2
case_indent = true
space_redirects = true
language_dialect = bash

[*.bats]
indent_style = space
indent_size = 2
language_dialect = bats
```

`case_indent` and `language_dialect` need shfmt 3.15.0 or newer, the version pinned in the default tools table. Older shfmt versions ignore them without an error, so the check passes while the setting has no effect. For a project that pins an older shfmt, use `switch_case_indent` and `shell_variant` instead. shfmt 3.15.0 and newer accept both spellings and let `case_indent` and `language_dialect` win when both are set.

```bash
shfmt -d scripts tests
```

`-d` prints a diff and exits non-zero when a file needs formatting. Use `-w` to write changes. `.editorconfig` selects the Bash dialect for `.sh` files and the BATS dialect for `.bats` files. Formatting options apply only when shfmt runs without parser or printer flags; `-i` and `-ci` disable them. Use `-ln bats` only when a BATS file does not use the `.bats` extension.

Match the project's existing indentation. Set `indent_style = tab` or `indent_size = 4` when the project already uses them.

## BATS

BATS is the default test framework. If the project uses BATS, pin the BATS version listed in the default tools table, and install it with the project's package manager or from the `bats-core/bats-core` repository. In CI, use `bats-core/bats-action` with the reviewed `bats-version` input, and record the installed version with `bats --version`. If the project uses another framework, apply the same test design rules with that framework.

For test design, fixtures, helper usage, and test execution, see `testing.md`.

Install the helper libraries through the project's package manager, or vendor them under `test/test_helper` when the project does not use a package manager. Set `BATS_LIB_PATH` to the directory that contains the installed libraries when the project uses `bats_load_library` (bats-core 1.6.0 or later). Commonly used helper libraries include `bats-support`, `bats-assert`, `bats-file`, and `bats-detik`. See `testing.md` for `bats_load_library` and `load` usage.

## Pre-commit

pre-commit is the default hook manager. If the project uses pre-commit, run the same lint and formatting checks locally that CI runs. Pin every remote hook to a reviewed revision, and pin every local hook to the tool version in the default tools table. If the project uses another hook manager, apply the same rule.

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: check-added-large-files
      - id: end-of-file-fixer
      - id: trailing-whitespace
  - repo: https://github.com/koalaman/shellcheck-precommit
    rev: v0.12.0
    hooks:
      - id: shellcheck
        args: ["--severity=warning", "-x"]
  - repo: local
    hooks:
      - id: shfmt
        name: shfmt
        entry: shfmt -d
        language: system
        types: [shell]
        exclude: '\.bats$'
```

```bash
pre-commit install
pre-commit run --all-files
```

Pin each remote `rev` to a reviewed version tag. Run `pre-commit autoupdate` deliberately and review the diff. The shfmt hook is local, so `shfmt` must be on `PATH` at the version in the default tools table. Install that version as described in Tool acquisition. Run `shfmt -d tests` separately for `.bats` files.

Choose one source of formatting settings for the hook. If the hook passes `-i` or any other parser or printer flag, shfmt ignores all `.editorconfig` formatting options, not only indentation. In that mode, set every required formatting option in the hook arguments; use `-i 0` for tabs and `-i 4` for four spaces. If the hook should use `.editorconfig`, pass only generic flags such as `-d`. The local shfmt hook above passes only `-d`, so it reads `.editorconfig`. The official ShellCheck hook runs in Docker. If Docker is unavailable, run ShellCheck directly.

## CI integration

Run the project's linter, formatter, and test framework in every CI pipeline that contains shell scripts. Use a version matrix that includes the confirmed minimum Bash and the newest supported Bash. The example uses ShellCheck, shfmt, BATS, and pre-commit. It pins the BATS action release and the BATS tool release separately: `bats-action` has its own release tag, and `bats-version` selects the BATS release. It installs shfmt as a pinned release binary and verifies its SHA-256 checksum. Replace the example versions with the project's confirmed values. Replace the shfmt checksum with the SHA-256 digest that GitHub shows for the matching shfmt release asset. Each Linux matrix value must be an existing `bash` image tag:

GitHub Actions example:

```yaml
name: CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  # Host runner: pre-commit (the ShellCheck hook runs via Docker; Docker exists on ubuntu runners)
  lint:
    name: Lint (pre-commit)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1

      - name: Install pre-commit
        run: pipx install pre-commit==4.7.0

      # Pinned release binary, checksum verified. Upstream publishes no sha256sums.txt
      # since v3.13; take the digest from the GitHub release asset for shfmt_v3.15.0_linux_amd64.
      - name: Install shfmt
        env:
          SHFMT_VERSION: "3.15.0"
          SHFMT_SHA256: "f2492d84c0608cccadabf7b1f94f0b669352f17c5d19ecac5f1418b6835f5e41"
        run: |
          asset="shfmt_v${SHFMT_VERSION}_linux_amd64"
          bin_dir="${RUNNER_TEMP}/shfmt-bin"
          mkdir -p "${bin_dir}"
          curl -fsSL -o "${bin_dir}/shfmt" \
            "https://github.com/mvdan/sh/releases/download/v${SHFMT_VERSION}/${asset}"
          echo "${SHFMT_SHA256}  ${bin_dir}/shfmt" | sha256sum -c -
          chmod 0755 "${bin_dir}/shfmt"
          echo "${bin_dir}" >> "${GITHUB_PATH}"

      - name: Record tool versions
        run: |
          /bin/bash --version
          shellcheck --version | head -1
          shfmt --version
          pre-commit --version

      - name: Pre-commit
        run: pre-commit run --all-files

      - name: Format check (BATS)
        run: shfmt -d tests

  # Host runner: each matrix entry runs the suite inside the official bash:<version> image
  linux:
    name: Linux Bash ${{ matrix.bash }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        bash: ["3.2", "4.4", "5.0", "5.1", "5.3"]
    steps:
      - uses: actions/checkout@v7.0.1

      - name: Setup BATS
        id: setup-bats
        uses: bats-core/bats-action@4.1.0
        with:
          bats-version: "v1.14.0"

      - name: Record tool versions
        env:
          BASH_MATRIX: ${{ matrix.bash }}
        run: |
          bats --version
          actual="$(docker run --rm "bash:${BASH_MATRIX}" bash -c 'printf %s "$BASH_VERSION"')"
          echo "Bash in bash:${BASH_MATRIX}: ${actual}"
          if [[ "${actual}" != "${BASH_MATRIX}."* ]]; then
            echo "expected Bash ${BASH_MATRIX}.x, got ${actual}" >&2
            exit 1
          fi

      - name: Test
        env:
          BASH_MATRIX: ${{ matrix.bash }}
          BATS_LIB_PATH: ${{ steps.setup-bats.outputs.lib-path }}
        run: |
          mounts=(-v "${HOME}/.local/share/bats:/opt/bats:ro")
          for lib in support assert detik file; do
            mounts+=(-v "/usr/lib/bats-${lib}:/usr/lib/bats-${lib}:ro")
          done
          docker run --rm \
            --user "$(id -u):$(id -g)" \
            -e HOME=/tmp \
            -e BATS_LIB_PATH \
            -v "${GITHUB_WORKSPACE}:${GITHUB_WORKSPACE}" -w "${GITHUB_WORKSPACE}" \
            "${mounts[@]}" \
            "bash:${BASH_MATRIX}" \
            bash /opt/bats/bin/bats tests/

  # Host runner: system Bash 3.2 (no Docker on macOS runners, so no pre-commit here)
  macos:
    name: macOS Bash 3.2
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v7.0.1

      - name: Setup BATS
        id: setup-bats
        uses: bats-core/bats-action@4.1.0
        with:
          bats-version: "v1.14.0"

      - name: Pin system Bash first on PATH
        run: |
          mkdir -p "${RUNNER_TEMP}/bash32"
          ln -sf /bin/bash "${RUNNER_TEMP}/bash32/bash"
          echo "${RUNNER_TEMP}/bash32" >> "${GITHUB_PATH}"

      - name: Record tool versions
        run: |
          /bin/bash --version
          bats --version
          if [[ "${BASH_VERSION}" != 3.2.* ]]; then
            echo "expected Bash 3.2.x, got ${BASH_VERSION}" >&2
            exit 1
          fi

      - name: Test
        env:
          BATS_LIB_PATH: ${{ steps.setup-bats.outputs.lib-path }}
        run: /bin/bash "$(command -v bats)" tests/
```

The `lint` job runs on the Linux host runner, where Docker is available for the ShellCheck hook. Its `shellcheck --version` line reports the runner's own ShellCheck, which can differ from the version the hook runs; the hook's version appears in the pre-commit output. The `linux` job runs the BATS suite once per Bash version with `docker run` and the official `bash:<version>` image. Its `Record tool versions` step fails the job when the Bash in the image does not match the matrix value, so the matrix key always selects what runs. The `macos` job puts a `bash` link to `/bin/bash` first on `PATH`, so that `bash` resolves to the system Bash 3.2 in every later step, and fails the job if it does not.

Pin every action to a full release tag, for example `actions/checkout@v7.0.1`. Never use a floating tag such as `@v4`: it is mutable by design, because the maintainer moves it to each new `v4.x.y` release. A full release tag is not meant to move, but the owner can still re-point it to a different commit. For stricter security, pin to a full commit SHA, which cannot change, and keep the tag in a comment: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1`. Use the full release tag when human readability is preferred.

Set `permissions: contents: read` at workflow level. Grant `contents: write` only to a job that publishes a release.

Run the pre-commit step only on the Linux host runner: the ShellCheck hook runs in Docker, and `macos-latest` has no Docker. Run the BATS suite on every Bash version in the matrix. Run each Linux version with `docker run` on the host runner and the official `bash:<version>` image. Do not use a `container:` job to run the Linux matrix versions. The `bash` images do not include `/bin/bash`. The `bash` images provide Bash at `/usr/local/bin/bash`. Add a matrix entry for each intermediate version that the feature matrix requires. For the full portability test matrix and its rationale, see `portability.md`.

## Tool acquisition

Install the project's chosen tool through the project's package manager or the install reference in the default tools table. Do not install a second tool for a role that the project already fills.

Pin the version in the project's lockfile, pre-commit `rev`, repository tag, or CI action input. Run the tool's version command and record the result in CI logs. Update the local and CI pin sources together.

For Bash itself, see `version-awareness.md`. For runtime utilities, see `portability.md`.

## See also

- `testing.md` for test design, BATS examples, fixtures, and test isolation.
- `portability.md` for runtime utility portability and the Bash feature matrix.
- `version-awareness.md` for target Bash version detection and modes.
