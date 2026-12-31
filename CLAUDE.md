# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ensembler is a Rust library for executing external commands with async output handling and progress reporting. Built on Tokio, it provides line-based output capture, secret redaction, cancellation support, and integration with the `clx` progress bar crate.

## Build and Test Commands

```bash
# Full CI pipeline (clippy + tests + example)
mise run ci

# Individual commands
cargo clippy          # Lint
cargo test            # Run all tests
cargo run --example run  # Run the example

# Run a single test
cargo test test_name
```

## Architecture

The library has three source files:

- **src/lib.rs** - Public API exports (`CmdLineRunner`, `CmdResult`, `Error`, `Result`)
- **src/cmd.rs** - Core `CmdLineRunner` builder struct with fluent API for command execution
- **src/error.rs** - Error types using `thiserror`

### Key Design Patterns

- **Builder pattern**: `CmdLineRunner::new("cmd").arg("x").env("K","V").execute().await`
- **Line-based processing**: Output is read line-by-line via `BufReader`, not raw bytes
- **Concurrent I/O**: Tokio tasks independently handle stdout/stderr/stdin
- **Global PID tracking**: `RUNNING_PIDS` static `HashSet` enables `kill_all(signal)` for batch termination

### Platform Differences

- **Unix**: Uses `nix` crate for signal handling
- **Windows**: Commands wrapped with `cmd.exe /c`, uses `taskkill /F /T` for termination

## Testing

Tests are in `tests/integration.rs`. All tests are async using `#[tokio::test]`. The test suite covers basic execution, output capture, error handling, secret redaction, stdin piping, cancellation, and environment variables.

## Important Constraints

- MSRV is Rust 1.97.0 - don't use newer language features
- Never build with `--release` flag

## Releases

Never tag, publish or bump the version by hand. `start-release.yml` cuts `release/<version>` from the newest commit on `main` that passed CI, daily if a release is due (`communique.toml`) or by hand. It starts `release-plz.yml` on `main`, which tests that commit and calls communique's shared workflow. That writes the notes, has the changes reviewed, waits for the maintainer in the environment `release`, publishes, and merges the release back with a merge commit. The name `release-plz.yml` is bound to crates.io's trusted publishing; it doesn't use release-plz.

- Other pull requests can merge meanwhile. They go into the next release.
- Never squash or rebase a release pull request, never force-push its branch, and never merge it by hand: the tag has to stay in `main`'s history.
- The version comes from the conventional commits since the last release: `feat` raises the minor version, `!` the major one, anything else that changes the crate the patch version. CI's `semver` job fails if a pull request breaks the API without `!` in its title. It doesn't report additions, so give those a `feat` title. After changing the title, repeat that job.
- If a check of the release fails, fix it on `main`, and once CI has passed there, run `start-release.yml` with `replace`. Without it, a release whose pull request passed is kept as it is. If the version changes by that, close the old release pull request first. If publishing stops halfway, repeat the failed jobs of that run.
- If the merge back conflicts with `main` after publishing, repeating the job doesn't help. Resolve the conflict on the release branch with a merge of `main`, push it, and run `release-plz.yml` on `main` again with that branch. It publishes nothing twice: it tests the branch and merges it back.

## Replies about fixes

When you reply to someone about a fix for a problem they reported, end the reply with this text, above any AI disclosure: "If this works for you, a 👍 is all we need. No need to write up what you tested or how the fix works. If something's still broken or you need something else, say so in the first line, and put any supporting detail in a `<details>` block." Don't list what you haven't tested unless the maintainer needs that person to check it.
