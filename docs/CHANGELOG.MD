# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

Use `sphinx-build --version` to determine the current version of sphinx in use

## [Unreleased]

### Changed

- Make Mythic-built native payloads the default documented workflow, with automatic per-build association and an optional explicit standalone fallback.

- Document the `merlin_c2` service name and native profile configuration-file repair.

### Added

- Add Mythic integration, native setup, troubleshooting and precise validation coverage, with navigation to bundled documentation.

### Changed

- Clarify the first compatible file-transfer release order so combined server archives include matching Agent, DLL and CLI binaries.
- Stop referring to a missing Sphinx static directory so strict HTML documentation builds pass.

### Added

- Document scoped automation tokens, the local read-only MCP endpoint, Agent task results, and the password CLI workflow.
- Document standalone bounded file transfers, progress, cancellation, storage, retry and upgrade requirements across the server, CLI and Agent pages.
- Document the protected server configuration file, launch flag precedence, and automatic listener restoration and saves. Thanks to @k33pn3xtlvl for proposing server-side listener persistence in [PR #154](https://github.com/Ne0nd0g/merlin/pull/154).

### Changed

- Document WinHTTP's explicit HTTP proxy selection, unsupported authentication, automatic Windows selection when no payload proxy is supplied, and observed direct routing of loopback destinations on Windows Server 2022.
- Document JA3 rollback counts, recovery behavior, agent information, and the startup JA3 exception.
- Document the `parrot` command's required protocols, error handling, reset, JA3 replacement and rollback, and the browser strings the agent accepts.
- Correct the startup precedence of `-ja3` and `-parrot`: `-ja3` overrides `-parrot`.
- Document immediate `URLS` updates and validation for running HTTP-family listeners.
- Document reliable HTTP-family listener restart and startup errors.

## 2.1.0 - 2023-11-03

### Added

- Added `parrot` & `secure` commands for the Agent CLI arguments and Makefile
  - Added `parrot` command to the Merlin CLI 
- Documentation for proxying Agent DLL provided by @HuskyHacks in [PR 136](https://github.com/Ne0nd0g/merlin/pull/136)

## 2.0.0 - 2023-10-27

### Added 

- Merlin Command Line Interface (CLI) help
  - Added `cli`, `commands`, and `listeners` help pages
- Top level FAQ section

### Changed

- Updated documentation and associated commands to support Merlin version 2.0.0
- Moved the menu commands from the Server section to the CLI section
- Condensed Quick Start into a single page
- Updated the Custom Build section with a Merlin Agent makefile variables
- Moved logging information to individual sections like Server and CLI

## 1.0.0 - 2023-05-15

### Added

- Initial release
- Successfully built with: `sphinx-build 7.0.1`
