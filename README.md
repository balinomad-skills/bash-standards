# bash-standards

[![CI](https://github.com/balinomad-skills/bash-standards/actions/workflows/ci.yml/badge.svg)](https://github.com/balinomad-skills/bash-standards/actions/workflows/ci.yml) [![Latest release](https://img.shields.io/github/v/release/balinomad-skills/bash-standards)](https://github.com/balinomad-skills/bash-standards/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Triggers on all Bash scripting tasks: writing, reviewing, debugging, and improving shell scripts. Provides Bash coding standards for correctness, portability, security, error handling, process control, argument parsing, and testing. Also triggers when .sh files are present, or when the user mentions bash, shell script, shebang, shellcheck, set -euo pipefail, trap, signal, lock, timeout, getopts, or asks to automate tasks with a shell. Keywords: bash, shell script, .sh, shell automation, shellcheck, CI script, DevOps bash, bash function, bash array, bash error handling, bash process control. Does not apply to sh/zsh/fish/PowerShell scripts, general Linux command-line questions with no scripting component, or tasks where Go, Python, or another language skill is already active for the same file.

## Install

### Claude Code

Download `bash-standards.zip` from the [latest release](https://github.com/balinomad-skills/bash-standards/releases/latest), then unzip it into your skills folder. The ZIP contains only the skill folder, with no repository files.

```bash
unzip bash-standards.zip -d ~/.claude/skills
```

### skills.sh

```bash
npx skills add balinomad-skills/bash-standards
```

Requires Node.js 22.20.0 or newer (the current `skills` package minimum). The command installs from the repository, not from the release ZIP. It installs into the current project by default. Add `-g` to install for all projects, `-a <agent>` to target specific agents, and `-y` to skip prompts. See the [skills CLI reference](https://skills.sh/docs/cli) for source formats and all options.

`npx skills update bash-standards` updates the installed skill from its tracked source.

### SkillMD

```bash
npx get-skill add balinomad-skills/bash-standards
```

Requires Node.js 18 or newer (the SkillMD CLI minimum). The command installs the full skill folder, including references. In a terminal, it asks for the scope and the agents to link. Use `-p` for the current project, `-g` for all projects, and `-a <agent>` to target specific agents. Add `-y` to skip prompts; with `-y`, the CLI selects project scope in a project directory and global scope otherwise. See the [SkillMD CLI reference](https://skillmd.com/docs/cli) for all options and install locations.

`npx get-skill update bash-standards` re-fetches the skill from the source recorded in the SkillMD lock file.

### claude.ai

Download `bash-standards.zip` from the [latest release](https://github.com/balinomad-skills/bash-standards/releases/latest). In claude.ai, open Customize > Skills, select the + button, choose + Create skill, then choose Upload a skill, and select the ZIP. Skills in claude.ai require code execution to be enabled.

### Other agents that read the Agent Skills format

Copy the `bash-standards/` folder from the release ZIP or from the repository to wherever that tool looks for skills. Do not install the repository files as the skill.

### No file upload or skill support

Download `bash-standards.txt` from the [latest release](https://github.com/balinomad-skills/bash-standards/releases/latest). It flattens this skill into one document for a chat-based LLM that has no file-upload or skill-execution support and can accept a document of this size.

Paste the block below as the message itself, with the full contents of the downloaded `bash-standards.txt` immediately after it, in the same message. The quoted block is a wrapper issued by you, not a copy of the embedded block.

> Ingest the provided skill content. Parse the custom boundaries to reconstruct the directory structure. Treat `SKILL.md` and all enclosed files as your strict operational baseline for this entire session. Evaluate `SKILL.md` for any initialization protocol, preflight check, or starting instruction. If present, execute it immediately as your first response. If absent, acknowledge ingestion and wait for my next instruction.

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

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md). Released under the MIT license, see [LICENSE](LICENSE).
