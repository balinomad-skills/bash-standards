# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-19

### Added

- Add the decision procedure for choosing between `if`, `&&`, and `||`.
- Add the release version gate, Agent Skills validation, SkillMD lint, and release asset comparison checks.

### Changed

- Correct guidance and examples for error handling, input validation, arrays, cleanup, `grep` status, functions, naming, ShellCheck, testing, portability, formatting, and tooling.
- Update the release scripts to discover the skill folder and reject symlinks.
- Rework the README install and documentation sections and add the SkillMD badge.

## [1.1.0] - 2026-12-16

### Changed

- Replace the remote shfmt pre-commit hook with a local hook that reads `.editorconfig` and pins to the tool version in the default tools table.
- Change the default Formatter install reference to `mvdan/sh` `v3.15.0`.

## [1.0.0] - 2026-12-15

Initial release.
