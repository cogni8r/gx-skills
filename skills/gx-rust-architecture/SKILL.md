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

- For code organization, treat every Rust module under `src/features/`, including nested modules, as a feature.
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

## Business feature documentation

- Start with a product area. Identify groups of behaviors that serve one business purpose, share closely related rules, and depend little on other groups (high cohesion, low coupling). Document each such business feature separately, regardless of module or crate boundaries.
- Keep one Markdown document per business feature in the project's root `docs/` directory, shared by client and server. For example, describe goal setting and progress tracking together in `docs/time-tracker/goals.md` when they share the same goal rules. Do not create a README for each module.
- Briefly explain the purpose, business rules, key conditions, outcomes, and exceptions. Omit implementation details and client/server breakdowns.
- When adding a business feature or changing its behavior, update the affected documents in the same change. Create any that are missing. Leave documentation untouched for internal changes that preserve behavior, even if a document is missing.

## Shared contracts

When crates share a contract, define its types once and group them by domain. Implementations may depend on the contract. Keep the contract independent of its consumers and leave UI state, persistence details, and business logic in the implementing crates. A dedicated contract crate is optional.
