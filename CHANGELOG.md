# Changelog

## [1.1.8](https://github.com/jdx/ensembler/compare/v1.1.7...v1.1.8) - 2026-12-26

### Other

- *(deps)* update rust crate indexmap to v2.15.0 ([#195](https://github.com/jdx/ensembler/pull/195))
- *(deps)* update rust crate tokio to v1.54.2 ([#194](https://github.com/jdx/ensembler/pull/194))
- *(deps)* update serde_json to 1.0.157 to fix audit advisories ([#191](https://github.com/jdx/ensembler/pull/191))
- *(deps)* update rust crate console to v0.16.8 ([#187](https://github.com/jdx/ensembler/pull/187))
- *(deps)* update rust crate clx to v3.0.7 ([#186](https://github.com/jdx/ensembler/pull/186))
- *(deps)* update rust crate clx to v3.0.6 ([#183](https://github.com/jdx/ensembler/pull/183))
- fix beta clippy lints ([#178](https://github.com/jdx/ensembler/pull/178))

## [1.1.7](https://github.com/jdx/ensembler/compare/v1.1.6...v1.1.7) - 2026-11-27

### Fixed

- *(deps)* update rust crate nix to 0.32 ([#176](https://github.com/jdx/ensembler/pull/176))

## [1.1.6](https://github.com/jdx/ensembler/compare/v1.1.5...v1.1.6) - 2026-10-01

### Fixed

- keep interactive commands in the caller's process group ([#141](https://github.com/jdx/ensembler/pull/141))

## [1.1.5](https://github.com/jdx/ensembler/compare/v1.1.4...v1.1.5) - 2026-09-27

### Fixed

- keep carriage returns in a failed command's error output ([#136](https://github.com/jdx/ensembler/pull/136))

## [1.1.4](https://github.com/jdx/ensembler/compare/v1.1.3...v1.1.4) - 2026-09-27

### Fixed

- keep carriage returns and invalid UTF-8 lines in captured output ([#134](https://github.com/jdx/ensembler/pull/134))

## [1.1.3](https://github.com/jdx/ensembler/compare/v1.1.2...v1.1.3) - 2026-07-28

### Fixed

- *(deps)* update rust crate clx to v3 ([#121](https://github.com/jdx/ensembler/pull/121))

## [1.1.2](https://github.com/jdx/ensembler/compare/v1.1.1...v1.1.2) - 2026-05-03

### Other

- set dev profile debug to 1 ([#97](https://github.com/jdx/ensembler/pull/97))

## [1.1.1](https://github.com/jdx/ensembler/compare/v1.1.0...v1.1.1) - 2026-04-17

### Fixed

- *(deps)* update rust crate clx to v2 ([#93](https://github.com/jdx/ensembler/pull/93))

## [1.1.0](https://github.com/jdx/ensembler/compare/v1.0.2...v1.1.0) - 2026-04-12

### Added

- *(cmd)* add new_direct and raw_arg for Windows quoting ([#89](https://github.com/jdx/ensembler/pull/89))

## [1.0.2](https://github.com/jdx/ensembler/compare/v1.0.1...v1.0.2) - 2026-02-22

### Fixed

- make execute() future Send and use process groups for clean kills ([#71](https://github.com/jdx/ensembler/pull/71))

## [1.0.1](https://github.com/jdx/ensembler/compare/v1.0.0...v1.0.1) - 2026-02-21

### Other

- *(deps)* bump clx from <1 to 1 ([#70](https://github.com/jdx/ensembler/pull/70))

## [1.0.0] - 2026-01-31

### Added
- `#[non_exhaustive]` attribute on `Error` enum for future compatibility
- `timeout()` method for setting command timeouts
- `allow_non_zero()` method to allow non-zero exit codes without error
- `Error::Cancelled` variant for cancelled commands
- `Error::TimedOut` variant for timed out commands
- Optional `progress` feature flag (enabled by default) for `clx` progress bar integration
- Comprehensive test suite

### Changed
- Improved error handling throughout the codebase
- Use Aho-Corasick algorithm for efficient multi-pattern secret redaction

### Fixed
- Replaced `unwrap()` calls with proper error handling
