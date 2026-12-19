# SQL review

The checks below are not exhaustive. Trace changed queries through their callers, including SQL built with strings, macros, or query builders.

Account for unapplied migrations before treating a difference between the live schema and the code as a defect.

## Applicable skills

- Apply `gx-sqlite` to SQLite schemas and queries, including SQL in migrations and application code. Identify the target database from the change and its context.
- Apply `gx-rust-sqlx` to queries and migrations managed by Rust SQLx, regardless of driver. When checking offline metadata, use `cargo sqlx prepare --check` or the project's check-only equivalent.

## Temporary databases for project checks

Project checks may create, migrate, populate, and remove a database solely for that run without a user-supplied connection. Inspect the task and its dependencies to verify that writes target only the disposable database and leave project files unchanged.

If a check needs PostgreSQL and the project does not provision a database, look for a running local development server at `localhost:5432`. Use the default local role (normally the OS username, or `postgres` where configured). Verify noninteractive access and permission to create databases. A successful `pg_isready` probe alone is insufficient.

Use the local maintenance connection only to verify access and create or drop the temporary database. Give it a unique name, point the checks exclusively at it, and drop it on success or failure only if this run created it. Report any cleanup failure.

If access or isolation cannot be verified, skip the affected steps, run independent checks, and report the gap.

## Optional read-only access to existing databases

Inspect an existing database only when the user explicitly supplies a target for this review. Accept a PostgreSQL connection string, an existing SQLite path or URI, or the name of an environment variable holding the target. Never infer permission from project configuration or available credentials.

```text
$gx-code-review Review staged changes using the PostgreSQL URL in REVIEW_DATABASE_URL.
$gx-code-review Review the embedded queries against SQLite file:review.db?mode=ro
```

Prefer a named variable. Keep secrets out of prompts, command arguments, logs, and reports. If only the main agent can access the connection safely, it may run a specific read requested by the reviewer and return a redacted result.

- Start with schema metadata and plans. Read data only to test a specific hypothesis. Prefer aggregates or a minimal sample. Bound execution time and output, and report conclusions without raw rows.
- Inspect the entire statement for side effects, including modifying CTEs and function calls. Never run migrations or writes against an existing database. Keep review credentials out of builds and tests and prevent implicit connections to existing databases.
- **PostgreSQL** — Use a dedicated session with `BEGIN READ ONLY` and a short local `statement_timeout`. Use plain `EXPLAIN` for plans. Avoid `EXPLAIN ANALYZE`, which executes the statement. End the transaction promptly with `ROLLBACK`.
- **SQLite** — Open the existing file read-only with URI `mode=ro` or the client's equivalent. Use `EXPLAIN QUERY PLAN` for plans. Do not create a missing database.

If the connection is absent, unavailable, or unsafe to use, continue with source and migration analysis. State which relevant assumptions remain unverified.
