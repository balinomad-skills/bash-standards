# bash-standards

[![CI](https://github.com/balinomad-skills/bash-standards/actions/workflows/ci.yml/badge.svg)](https://github.com/balinomad-skills/bash-standards/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/balinomad-skills/bash-standards)](https://github.com/balinomad-skills/bash-standards/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![SkillMD](https://skillmd.com/badge/balinomad-skills/bash-standards.svg)](https://skillmd.com/skills/balinomad-skills/bash-standards)

Triggers on all Bash scripting tasks: writing, reviewing, debugging, and improving Bash scripts, including BATS tests. Provides Bash coding standards for correctness, portability, hardening, trap and exit handling, process control, option parsing, and test practices. Also triggers when Bash scripts, .sh files with a Bash shebang, or .bats files are present, or when the user mentions bash, Bash shebang, shellcheck, set -e, pipefail, Bash trap, Bash signal handling, flock in a Bash script, Bash timeout, getopts, BATS, or asks to automate tasks with a Bash shell script. Keywords: bash, Bash script, Bash shell script, .sh, .bats, shellcheck, Bash CI script, bash function, bash array, Bash exit code, Bash command substitution. Does not apply to POSIX sh, zsh, fish, or PowerShell scripts, general Linux command-line questions with no scripting component, or tasks where Bash appears only incidentally inside Go, Python, PHP, or other non-Bash work.

## Install

### Claude Code

Download `bash-standards.zip` from the [latest release](https://github.com/balinomad-skills/bash-standards/releases/latest), then unzip it into your skills folder. The ZIP contains only the skill folder, with no repository files.

```bash
unzip bash-standards.zip -d ~/.claude/skills
```

To remove the skill, delete `~/.claude/skills/bash-standards`.

### skills.sh

```bash
npx skills add balinomad-skills/bash-standards
```

Requires Node.js 22.20.0 or newer (the current `skills` package minimum). The command installs from the repository, not from the release ZIP. It installs into the current project by default. Add `-g` to install for all projects, `-a <agent>` to target specific agents, and `-y` to skip prompts. See the [skills.sh listing](https://skills.sh/skills/balinomad-skills/bash-standards) for install counts and audit results, and the [skills CLI reference](https://skills.sh/docs/cli) for source formats and all options.

`npx skills update bash-standards` updates the installed skill from its tracked source.

To remove the skill, run `npx skills remove bash-standards`. Add `-g` for a global install, and `-a <agent>` to remove it from named agents only.

### SkillMD

```bash
npx get-skill add balinomad-skills/bash-standards
```

Requires Node.js 18 or newer (the SkillMD CLI minimum). The command installs the full skill folder, including references. In a terminal, it asks for the scope and the agents to link. Use `-p` for the current project, `-g` for all projects, and `-a <agent>` to target specific agents. Add `-y` to skip prompts; with `-y`, the CLI selects project scope in a project directory and global scope otherwise. See the [SkillMD CLI reference](https://skillmd.com/docs/cli) for all options and install locations.

`npx get-skill update bash-standards` re-fetches the skill from the source recorded in the SkillMD lock file.

To remove the skill, run `npx get-skill remove bash-standards`. Add `-g` or `-p` to match the install scope. Add `-a <agent>` to unlink one agent and keep the canonical copy.

### claude.ai

Download `bash-standards.zip` from the [latest release](https://github.com/balinomad-skills/bash-standards/releases/latest). In claude.ai, open Customize > Skills, select the + button, choose + Create skill, then choose Upload a skill, and select the ZIP. Skills in claude.ai require code execution to be enabled.

To remove the skill, open Customize > Skills, open the skill, select the menu at the top of the page, then Delete. Confirm.

### Other agents that read the Agent Skills format

Copy the `bash-standards/` folder from the release ZIP or from the repository to wherever that tool looks for skills. Do not install the repository files as the skill.

To remove the skill, delete the `bash-standards/` folder from that tool's skills directory.

### No file upload or skill support

Download `bash-standards.txt` from the [latest release](https://github.com/balinomad-skills/bash-standards/releases/latest). It flattens this skill into one document for a chat-based LLM that has no file-upload or skill-execution support and can accept a document of this size.

Paste the block below as the message itself, with the full contents of the downloaded `bash-standards.txt` immediately after it, in the same message. The quoted block is a wrapper issued by you, not a copy of the embedded block.

> Ingest the provided skill content. Parse the custom boundaries to reconstruct the directory structure. Treat `SKILL.md` and all enclosed files as your strict operational baseline for this entire session. Evaluate `SKILL.md` for any initialization protocol, preflight check, or starting instruction. If present, execute it immediately as your first response. If absent, acknowledge ingestion and wait for my next instruction.

Nothing is installed by this path, so there is nothing to remove.

## What's inside

Rules and reference guidance for Bash scripts, from the first line to the final review.

- Shebang choice and strict-mode setup
- Error handling, traps, process control, and exit codes
- Standard output and standard error separation
- ShellCheck compliance at warning level and above
- Script naming, formatting, and style
- Function design
- Security practices, including the ban on `eval` and on hardcoded secrets
- Common pitfalls and debugging
- Testing, CI integration, and linting

## Example prompts

- Review this `deploy.sh` before I add it to our CI pipeline. It creates a workspace, loops over service names, and calls a few helper functions, but I am not sure the error handling is correct.
- Write a Bash script that reads backup directories from a file, creates a timestamped archive for each one, and exits with a non-zero code if any archive fails.
- My script exits silently halfway through when a command fails. Add trap-based cleanup and proper exit codes so it prints the failing step to stderr.

## Documentation

- [Changelog](CHANGELOG.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Releases](https://github.com/balinomad-skills/bash-standards/releases)
- [Issues](https://github.com/balinomad-skills/bash-standards/issues)

## License

Released under the MIT license, see [LICENSE](LICENSE).
