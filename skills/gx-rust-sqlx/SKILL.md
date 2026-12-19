---
name: gx-rust-sqlx
description: Implicit rule for Rust projects using SQLx. Apply automatically when writing, changing, testing, or reviewing SQLx queries, pools, transactions, migrations, or offline builds with .sqlx. Skip explanation-only requests, standalone SQL, and Rust work unrelated to SQLx.
---

# Gx Rust SQLx

Check the project's SQLx version, enabled Cargo features, database driver and existing commands. Apply these rules to the requested work across all supported drivers. Preserve the project's migration format and deployment workflow. For review-only requests, report findings without editing files.

## Migrations

- For new projects, create reversible migrations with `cargo sqlx migrate add -r <name>`. Give each `.up.sql` and `.down.sql` pair one version distinct from all other migrations. Check for timestamp collisions when generating several pairs.
- Once a migration has run on a shared database, preserve its files. Make subsequent schema and data changes in new migrations.
- Undo schema changes in reverse dependency order. A schema rollback may discard data when dropping a column or table. Document exactly what will be lost in the down script.
- For the initial seed of a table that stores user data, clear the entire table on rollback with an unfiltered `DELETE` (e.g. `DELETE FROM projects;`). This removes both seed rows and rows added by users.
- Seed reference data in a separate migration. On rollback, identify only the rows it introduced using stable keys. Delete the entire seed set atomically. If user data references any seed row, fail the rollback and preserve **all** seed rows and user references. Use a single atomic delete with restrictive foreign keys or an equivalent transactional safeguard. Avoid cascades and nullified links.
- For new desktop apps and single-instance servers, run pending migrations before serving requests or using application data. Stop startup on failure. For distributed deployments, run migrations in a dedicated deployment step. When embedding migrations with `sqlx::migrate!`, ensure adding a migration file triggers a rebuild.

## Queries and results

- Require compile-time checks for every static application query the driver supports. Use `query!`, `query_as!` for a named result type, `query_scalar!` for a single column, or their checked file variants. Bind changing values. If schema access is missing or metadata is stale, restore the check or report the blocker. Never bypass it with an unchecked query.
- When the SQL structure varies at runtime, use `QueryBuilder`. Bind values with `push_bind` and select identifiers and SQL fragments from trusted alternatives. Test the generated query shapes.
- Use `execute` for statements returning no rows and check `rows_affected()` when the count matters. Use `fetch_one` for a required row, `fetch_optional` for an optional row, `fetch_all` for bounded results and `fetch` to stream large results. The single-row methods ignore additional rows. Enforce uniqueness separately when required.
- Distinguish a missing row from a nullable field. For example, `Option<Item>` represents a possible row and `Item.notes: Option<String>` represents nullable notes. Check outer joins before overriding inferred nullability. Preserve the underlying SQLx error when mapping failures to project errors.

## Pools and transactions

- Reuse a shared pool for each database configuration. Clone the pool handle when ownership is needed. Release connections promptly.
- Run all steps of an atomic operation through the same transaction, including helper calls. A query executed against the pool can use a different connection. Keep unrelated I/O outside the transaction, propagate commit errors and roll back on failure. Account for backend-specific implicit commits in DDL.

## Offline builds and verification

- In new projects, track generated `.sqlx` metadata in Git by default. After schema or query changes, refresh it with the project's command or `cargo sqlx prepare` against an isolated database with the target driver and current migrations. Include the generated changes. Never edit metadata by hand.
- Run `cargo sqlx prepare --check` against that schema. Match the preparation scope, including Cargo targets and features. For shared workspace metadata, use `--workspace` on both commands.
- Verify the build separately with `SQLX_OFFLINE=true`. Ensure Cargo recompiles the affected query macros, for example with a fresh target directory. Cached build artifacts can hide missing metadata.
- Use disposable databases for migration checks and integration tests. Run `up → down → up` and verify the resulting schema and data.
- Use `#[sqlx::test]` where supported or the project's isolated test harness. Apply real migrations and test successful writes and rollback after a failed step. Report any checks that could not run.
