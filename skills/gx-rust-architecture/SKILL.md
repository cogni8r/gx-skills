---
name: gx-rust-architecture
description: Implicit rule for Rust application architecture. Apply automatically when designing, changing, or reviewing module structure, code placement, shared contracts between crates, feature behavior, or feature documentation. Also apply when separating pure logic from side effects or writing or reviewing unit tests for that logic. Skip syntax explanations and unrelated local edits.
---

# Gx Rust Architecture

Apply these rules within the requested scope. Flag existing deviations in the affected code. Move files only when the task calls for it. For review-only requests, report findings without editing files.

## Module layout

- In each application crate, group domain code by feature under `src/features/`. Declare top-level features in `src/features.rs`. Entry points, initialization, application composition, and shared infrastructure may live outside the feature tree.
- Throughout `src/`, use `<name>.rs` for a file-based module and `<name>/<child>.rs` for its children. Do not use `mod.rs` in hand-written source under `src/`. This rule excludes generated code and the `tests/` directory.

## Feature boundaries

- Treat every Rust module under `src/features/`, including nested modules, as a feature.
- Give each feature one clear responsibility. Keep its types, business logic, queries, handlers, routes, and views together as applicable.
- Keep items private by default. Expose only the interface callers need, with the narrowest sufficient visibility. Access other features through their interfaces and keep dependencies explicit.
- Keep domain code with its owning feature even when another feature needs it. Reserve `shared` for common infrastructure and domain-neutral code needed by multiple features.

## Child features

- A feature can start in a single file. When it grows unwieldy, consider splitting out cohesive responsibilities that can change independently. Keep helpers with their owner if they have no responsibility of their own.
- Put child features in the parent's matching directory. Use short names such as `tasks/sync.rs`. Repeat the parent name only to avoid ambiguity or a conflict.
- Keep child interfaces within the parent module. For example, declare `mod sync;` in `src/features/tasks.rs` and use `pub(super)` for the items the parent needs in `src/features/tasks/sync.rs`. Other features call the interface defined by `tasks`.

## Testing

- Separate pure logic from side effects. Keep database access, network calls, and system clock reads in the caller. Pass the values the logic needs as explicit arguments.
- Unit-test pure functions with fixed inputs and expected results.

## Feature documentation

- Give each feature its own `README.md` in the directory matching its module name, even for a single-file feature. Document `tasks.rs` in `tasks/README.md` and `tasks/sync.rs` in `tasks/sync/README.md`.
- State the feature's purpose, business rules, and key behavior, including important conditions, outcomes, and exceptions. Keep it concise. Omit filler and implementation details.
- When adding or changing a feature, create its README if missing and update any affected documentation in the same change.

## Shared contracts

When crates share a contract, define its types once and group them by domain. Implementations may depend on the contract. Keep the contract independent of its consumers and leave UI state, persistence details, and business logic in the implementing crates. A dedicated contract crate is optional.
