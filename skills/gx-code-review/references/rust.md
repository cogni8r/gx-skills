# Rust review

The checks below are not exhaustive. Investigate risks specific to the change even when all Cargo checks pass.

## Applicable skills

- Apply `gx-rust` to Rust code, including tests.
- Apply `gx-rust-sqlx` to SQLx queries, pools, transactions, migrations, and offline builds with `.sqlx`, regardless of driver.

## Verification

Identify affected crates from the selected changes, including manifests, features, build scripts, and dependency updates. Skip Cargo checks for unrelated changes in a mixed repository.

Look for verification tasks at the repository root and in affected workspaces and crates. Inspect `Makefile`, `justfile`, `Taskfile.yml`, `Makefile.toml`, Cargo aliases in `.cargo/config.toml`, and similar project tooling.

Read task definitions and their dependencies before running them. Prefer project checks and run additional relevant tasks that cover different risks. Skip tasks that modify project files, start services, or duplicate checks already run.

When no suitable project checks exist, run `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, and relevant `cargo test` cases for the affected crates. Use package selection in larger workspaces and supported feature combinations when features are mutually exclusive. Report any narrowed coverage.
