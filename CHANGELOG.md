# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.0.1-rc.1] - 2026-12-02

Pre-release of 4.0.1, containing upstream v4.0.0 plus the fork fix below. RC stage; install the local tarball as described in [docs/rc-install.md](docs/rc-install.md).

### Added

- feat: expose `generateCommitMessage` as a library API with bundled type declarations
- feat: add MiniMax as an AI provider
- feat(config): add `OCO_TICKET_FROM_BRANCH`, `OCO_EMOJI_FULL_SPEC` and `OCO_HOOK_AUTO_UNCOMMENT`
- feat(version): cache the version check and add a timeout

### Changed

- fix!: `oco --yes` never prompts, never stages files and never pushes. A missing requirement prints an error and exits with code 1.
- fix!: make the commit flow, the Git hook and large diffs reliable; each request of a large diff contains the changed lines only
- build: build the bundle during `npm version` and push the branch and the tag in one atomic push
- feat(models): replace the retired default models; a saved `gpt-4o-mini` now uses the default API URL
- fix: keep settings on upgrade and fix provider, config and proxy bugs
- fix(hook): preserve existing hooks and run `prepare-commit-msg` without node in `PATH`
- fix(deepseek): keep the DeepSeek endpoint when `OCO_API_URL` is unset
- fix(engine): never send OpenAI environment credentials to DeepSeek or Groq
- fix(flowise): send requests to the chatflow prediction URL
- fix(commit): report a missing Git repository before reading changes
- fix(git): exclude only lock files from the diff by their name

### Removed

- chore!: remove the OpenAI-compatible gateway providers `aimlapi`, `orcarouter`, `cheaperinference`, `requesty`, `atlascloud`, `uberllm`, `trustedrouter` and `aigrow`. Use `OCO_AI_PROVIDER=openai` with `OCO_API_URL`; migration 03 rewrites an existing config.
- chore: remove the GitHub Action entry point and its dependencies
- chore(deps): remove `inquirer`, `crypto`, `punycode` and `@octokit/*`; declare `undici`

### Fixed

- fix(i18n): use ASCII colon and space in the zh_CN and zh_TW commit examples. Upstream still ships the fullwidth form, which produces non-conforming commit headers.

[4.0.1-rc.1]: https://github.com/vlaw/opencommit/compare/v3.3.12-rc.1...HEAD

## [3.3.12-rc.1] - 2026-10-25

Pre-release of 3.3.12, containing upstream v3.3.11 plus the fixes below. RC stage; install the local tarball as described in [docs/rc-install.md](docs/rc-install.md).

### Added

- feat(config): support configurable GitMoji placement
- feat: add OrcaRouter as a named AI provider
- feat: enhance ignore file support with local and global configurations
- feat(reasoning): support reasoning model token controls

### Fixed

- fix(anthropic): support Claude Haiku 5.5
- fix(anthropic): pass baseURL to client and handle thinking model responses
- fix(deps): resolve npm audit vulnerabilities
- fix(deps): restore Node 20 and npm 10 compatibility
- fix(git): do not use external diff tools when getting git diff
- fix(hook): support git-managed paths and local providers
- fix(version): fetch latest version from public npm registry API
- fix(commit): cancel edited commit message on interrupt
- fix(deepseek): pass thinking as top-level request field
- fix(commitlint): handle missing prompts in commitlint config

### Changed

- chore(deps): sync deepseek model defaults with upstream master
- docs: align agent instructions

[3.3.12-rc.1]: https://github.com/di-sukharev/opencommit/compare/v3.3.11...HEAD

## [3.3.11-rc.1] - 2026-08-20

Pre-release of 3.3.11, containing upstream v3.3.10 plus the fixes below. RC stage; install the local tarball as described in [docs/rc-install.md](docs/rc-install.md).

### Changed

- refactor: centralize model fetching and error formatting
- refactor(setup): centralize provider metadata
- refactor(commit): centralize git push arguments
- refactor(cli): centralize forwarded argument filtering
- docs: target pull requests at master

### Fixed

- use ASCII colon and space in zh_CN/zh_TW commit examples
- fix(setup): use generic OpenAI model label
- fix: prevent stalls while processing large diffs
- fix: harden large diff processing

[3.3.11-rc.1]: https://github.com/di-sukharev/opencommit/compare/v3.3.10...HEAD

## [3.3.10-rc.1] - 2026-07-07

Pre-release of 3.3.10. RC stage; install the local tarball as described in [docs/rc-install.md](docs/rc-install.md).

### Fixed

- use ASCII colon and space in zh_CN/zh_TW commit examples ([52b2f98](https://github.com/di-sukharev/opencommit/commit/52b2f98))

[3.3.10-rc.1]: https://github.com/di-sukharev/opencommit/compare/v3.3.9...HEAD

## Past Stable Releases

For details on changes in past stable releases, see the [Releases page](https://github.com/di-sukharev/opencommit/releases).
Tags are listed below in reverse-chronological order (newest first) with their release date.

| Version | Released   | Notes                                                                           |
| ------- | ---------- | ------------------------------------------------------------------------------- |
| 3.3.9   | 2026-07-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.9)  |
| 3.3.8   | 2026-07-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.8)  |
| 3.3.7   | 2026-06-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.7)  |
| 3.3.6   | 2026-06-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.6)  |
| 3.3.5   | 2026-06-25 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.5)  |
| 3.3.4   | 2026-06-25 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.4)  |
| 3.3.3   | 2026-06-25 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.3)  |
| 3.3.2   | 2026-06-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.2)  |
| 3.3.1   | 2026-06-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.3.1)  |
| 3.2.21  | 2026-06-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.21) |
| 3.2.20  | 2026-06-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.20) |
| 3.2.19  | 2026-04-10 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.19) |
| 3.2.18  | 2026-04-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.18) |
| 3.2.17  | 2026-04-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.17) |
| 3.2.16  | 2026-04-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.16) |
| 3.2.15  | 2026-04-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.15) |
| 3.2.14  | 2026-02-24 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.14) |
| 3.2.13  | 2026-02-24 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.13) |
| 3.2.12  | 2026-01-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.12) |
| 3.2.11  | 2026-01-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.11) |
| 3.2.10  | 2025-08-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.10) |
| 3.2.9   | 2025-06-15 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.9)  |
| 3.2.8   | 2025-06-08 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.8)  |
| 3.2.7   | 2025-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.7)  |
| 3.2.6   | 2024-12-14 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.6)  |
| 3.2.5   | 2024-12-14 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.5)  |
| 3.2.4   | 2024-12-14 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.4)  |
| 3.2.3   | 2024-12-14 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.3)  |
| 3.2.1   | 2024-09-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.2.1)  |
| 3.1.2   | 2024-09-02 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.1.2)  |
| 3.1.1   | 2024-09-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.1.1)  |
| 3.0.20  | 2024-08-19 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.20) |
| 3.0.19  | 2024-08-19 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.19) |
| 3.0.18  | 2024-08-18 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.18) |
| 3.0.17  | 2024-07-20 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.17) |
| 3.0.16  | 2024-05-25 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.16) |
| 3.0.15  | 2024-05-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.15) |
| 3.0.12  | 2024-03-18 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.12) |
| 3.0.11  | 2024-03-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.11) |
| 3.0.10  | 2024-03-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.10) |
| 3.0.9   | 2024-02-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.9)  |
| 3.0.8   | 2024-02-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.8)  |
| 3.0.7   | 2024-02-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.7)  |
| 3.0.6   | 2024-02-27 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.6)  |
| 3.0.5   | 2024-02-27 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.5)  |
| 3.0.4   | 2023-09-18 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.4)  |
| 3.0.3   | 2023-09-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.3)  |
| 3.0.2   | 2023-09-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.2)  |
| 3.0.1   | 2023-09-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.1)  |
| 3.0.0   | 2023-09-03 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v3.0.0)  |
| 2.4.2   | 2023-07-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.4.2)  |
| 2.4.1   | 2023-07-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.4.1)  |
| 2.4.0   | 2023-07-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.4.0)  |
| 2.3.0   | 2023-07-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.3.0)  |
| 2.2.10  | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.10) |
| 2.2.9   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.9)  |
| 2.2.8   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.8)  |
| 2.2.7   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.7)  |
| 2.2.6   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.6)  |
| 2.2.5   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.5)  |
| 2.2.4   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.4)  |
| 2.2.3   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.3)  |
| 2.2.2   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.2)  |
| 2.2.1   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.1)  |
| 2.2.0   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.2.0)  |
| 2.1.4   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.1.4)  |
| 2.1.1   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.1.1)  |
| 2.1.0   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.1.0)  |
| 2.0.19  | 2023-05-22 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.19) |
| 2.0.18  | 2023-05-22 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.18) |
| 2.0.17  | 2023-05-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.17) |
| 2.0.16  | 2023-05-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.16) |
| 2.0.15  | 2023-05-19 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.15) |
| 2.0.14  | 2023-05-19 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.14) |
| 2.0.13  | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.13) |
| 2.0.12  | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.12) |
| 2.0.11  | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.11) |
| 2.0.10  | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.10) |
| 2.0.9   | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.9)  |
| 2.0.8   | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.8)  |
| 2.0.7   | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.7)  |
| 2.0.6   | 2023-05-04 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.6)  |
| 2.0.5   | 2023-04-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.5)  |
| 2.0.4   | 2023-04-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.4)  |
| 2.0.3   | 2023-04-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.3)  |
| 2.0.2   | 2023-04-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.2)  |
| 2.0.1   | 2023-04-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.0.1)  |
| 1.1.51  | 2023-04-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.51) |
| 1.1.50  | 2023-04-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.50) |
| 1.1.49  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.49) |
| 1.1.48  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.48) |
| 1.1.47  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.47) |
| 1.1.46  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.46) |
| 1.1.45  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.45) |
| 1.1.44  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.44) |
| 1.1.43  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.43) |
| 1.1.42  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.42) |
| 1.1.41  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.41) |
| 1.1.40  | 2023-04-05 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.40) |
| 1.1.39  | 2023-04-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.39) |
| 1.1.38  | 2023-04-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.38) |
| 1.1.37  | 2023-04-01 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.37) |
| 1.1.36  | 2023-03-30 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.36) |
| 1.1.35  | 2023-03-30 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.35) |
| 1.1.34  | 2023-03-30 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.34) |
| 1.1.33  | 2023-03-30 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.33) |
| 1.1.32  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.32) |
| 1.1.31  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.31) |
| 1.1.30  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.30) |
| 1.1.29  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.29) |
| 1.1.28  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.28) |
| 1.1.27  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.27) |
| 1.1.26  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.26) |
| 1.1.25  | 2023-03-29 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.25) |
| 1.1.24  | 2023-03-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.24) |
| 1.1.23  | 2023-03-28 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.23) |
| 1.1.22  | 2023-03-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.22) |
| 1.1.21  | 2023-03-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.21) |
| 1.1.20  | 2023-03-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.20) |
| 1.1.19  | 2023-03-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.19) |
| 1.1.18  | 2023-03-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.18) |
| 1.1.17  | 2023-03-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.17) |
| 1.1.16  | 2023-03-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.16) |
| 1.1.15  | 2023-03-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.15) |
| 1.1.14  | 2023-03-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.14) |
| 1.1.13  | 2023-03-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.13) |
| 1.1.12  | 2023-03-17 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.12) |
| 1.1.11  | 2023-03-16 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.11) |
| 1.1.10  | 2023-03-15 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.10) |
| 1.1.9   | 2023-03-14 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.9)  |
| 1.1.8   | 2023-03-14 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.8)  |
| 1.1.7   | 2023-03-13 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.7)  |
| 1.1.6   | 2023-03-13 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.6)  |
| 1.1.5   | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.5)  |
| 1.1.4   | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.4)  |
| 1.1.3   | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.3)  |
| 1.1.2   | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.1.2)  |
| 1.0.17  | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.17) |
| 1.0.16  | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.16) |
| 1.0.15  | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.15) |
| 1.0.14  | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.14) |
| 1.0.13  | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.13) |
| 1.0.12  | 2023-03-11 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.12) |
| 1.0.11  | 2023-03-10 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.11) |
| 1.0.10  | 2023-03-10 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.10) |
| 1.0.9   | 2023-03-10 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.9)  |
| 1.0.8   | 2023-03-09 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.8)  |
| 1.0.7   | 2023-03-09 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.7)  |
| 1.0.6   | 2023-03-09 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.6)  |
| 1.0.5   | 2023-03-09 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.5)  |
| 1.0.4   | 2023-03-09 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.4)  |
| 1.0.3   | 2023-03-09 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.3)  |
| 1.0.2   | 2023-03-07 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.2)  |
| 1.0.1   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1.0.1)  |
| 1       | 2023-05-21 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v1)      |
| 0.0.23  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.23) |
| 0.0.22  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.22) |
| 0.0.21  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.21) |
| 0.0.20  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.20) |
| 0.0.19  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.19) |
| 0.0.18  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.18) |
| 0.0.17  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.17) |
| 0.0.16  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.16) |
| 0.0.15  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.15) |
| 0.0.14  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.14) |
| 0.0.13  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.13) |
| 0.0.12  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.12) |
| 0.0.11  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.11) |
| 0.0.10  | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.10) |
| 0.0.9   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.9)  |
| 0.0.8   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.8)  |
| 0.0.7   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.7)  |
| 0.0.6   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.6)  |
| 0.0.5   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.5)  |
| 0.0.4   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.4)  |
| 0.0.3   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.3)  |
| 0.0.2   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.2)  |
| 0.0.1   | 2023-03-06 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v0.0.1)  |
| 2.1.3   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.1.3)  |
| 2.1.2   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.1.2)  |
| 2.1.1   | 2023-05-26 | [release notes](https://github.com/di-sukharev/opencommit/releases/tag/v2.1.1)  |

[Unreleased]: https://github.com/di-sukharev/opencommit/compare/v3.3.9...HEAD
