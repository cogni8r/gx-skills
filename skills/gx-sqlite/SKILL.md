---
name: gx-sqlite
description: Implicit rule for SQLite schema design and SQL. Apply automatically when designing, writing, changing, or reviewing SQLite schemas or queries, including SQL embedded in application code or migrations. Skip other SQL dialects, explanation-only requests, and tasks limited to tooling or migration workflows.
---

# Gx SQLite

Follow explicit project requirements and check the target SQLite version. Apply these defaults to the requested work. Preserve existing names and storage formats unless changing them is part of the task. For review-only requests, report findings without editing files.

## Naming

Use lowercase `snake_case` for identifiers and uppercase SQL keywords.

- **Regular tables.** Join the domain and plural entity name with a single underscore, as in `app_items` and `app_item_categories`.
- **Columns.** Use local names such as `id` and `name`. Name flags as predicates such as `is_active` or `has_access`.
- **Foreign keys.** Use `<domain>_<singular_entity>_id` with the target domain even within the same domain. For example, `app_item_category_id` references `app_item_categories(id)`. For multiple references to one table, prefix the role, as in `creator_app_user_id` and `reviewer_app_user_id`.
- **Explicit indexes.** Prefix the full table name with `idx_` or `uidx_` for unique indexes. Append the column names in index order, as in `idx_app_items_app_status_id_created_at` and `uidx_app_items_code`.

## Tables and values

- Use `STRICT` for new tables on SQLite 3.37 or later. Use `NOT NULL` for required values, `CHECK` for domain restrictions and `UNIQUE` for business or idempotency keys at their actual scope.
- Use `id INTEGER PRIMARY KEY` for entity tables. Add `AUTOINCREMENT` only when automatic reuse of previously committed IDs after deletion must be prevented.
- For regular tables, omit `id` on insert so SQLite assigns it. You may specify `id` explicitly for initial rows only in the migration that creates the table.
- Store flags as `INTEGER` constrained to 0 or 1, for example `is_active INTEGER NOT NULL CHECK (is_active IN (0, 1))`.
- Store instants such as `created_at` as `INTEGER` Unix seconds by default. When finer precision is required, name the unit explicitly, as in `started_at_ms`. Convert milliseconds to seconds before using SQLite's `unixepoch` modifier.
- Store calendar dates such as `due_date` as `TEXT` in `YYYY-MM-DD` format. Include units in duration names such as `duration_seconds`.

## Enum tables

- Use a singular entity name in `<domain>_<singular_entity>_enum`, as in `app_status_enum`. The corresponding foreign key is `app_status_id`.
- Insert, update, or delete enum values only through migrations. Treat these tables as read-only in application code.
- Assign a fixed, explicit `id` to every enum value in the migration. Preserve that ID when renaming the value.

```sql
INSERT INTO app_status_enum (id, name) VALUES (1, 'draft'), (2, 'published');
```

## Relationships

Keep related tables in the same SQLite database. Ensure `PRAGMA foreign_keys` returns `1` on each connection. Enable it before starting a transaction. Never define cascading deletes in migrations, whether through `ON DELETE CASCADE` or triggers.

For a simple many-to-many link, join both full table names with `_xref_` in the order that expresses the relationship. Items have tags, so `app_items` comes first. Use a composite primary key and `WITHOUT ROWID`. Give the association its own `id` when it becomes an independently referenced entity.

```sql
CREATE TABLE app_items_xref_app_tags (
    app_item_id INTEGER NOT NULL REFERENCES app_items(id),
    app_tag_id INTEGER NOT NULL REFERENCES app_tags(id),
    PRIMARY KEY (app_item_id, app_tag_id)
) STRICT, WITHOUT ROWID;
```

## Queries and indexes

- Bind input values as parameters. For dynamic identifiers or sort directions, select from known SQL fragments.
- List result columns explicitly and qualify ambiguous names. Write explicit joins with their matching conditions. For stable pagination, break ties with a unique key, for example `ORDER BY created_at DESC, id DESC`.
- Group writes that must succeed or fail together in a short transaction.
- Design indexes for actual filters, joins and ordering. Check coverage by existing keys and indexes first. The example key supports finding tags for an item. Consider an index on `app_tag_id` for reverse lookups and foreign key checks when deleting tags. Use `EXPLAIN QUERY PLAN` to investigate performance.
