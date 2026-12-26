---
name: gx-rust-architecture
description: Implicit rule for Rust application architecture. Apply automatically when designing, changing, or reviewing module structure, code placement, shared contracts between crates, feature behavior, or feature documentation. Also apply when separating pure logic from side effects or writing, changing, organizing, or reviewing Rust tests, including checks for duplicate or obsolete scenarios. Skip syntax explanations and unrelated local edits.
---

# Gx Rust Architecture

Apply these rules within the requested scope. Flag existing deviations in the affected code. Move files only when the task calls for it. For review-only requests, report findings without editing files.

## Module layout

- In each application crate, group domain code by feature under `src/features/`. Declare top-level features in `src/features.rs`. Entry points, initialization, application composition, and shared infrastructure may live outside the feature tree.
- Throughout `src/`, use `<name>.rs` for a file-based module and `<name>/<child>.rs` for its children. Do not use `mod.rs` in hand-written source under `src/`. This rule excludes generated code and the `tests/` directory.

## Feature boundaries

- A feature owns a distinct application capability. Its internal modules implement parts of that capability.
- Give each feature one clear responsibility. Keep its types, business logic, queries, handlers, routes, and views together as applicable.
- Keep items private by default. Expose only the interface callers need, with the narrowest sufficient visibility. Access other features through their interfaces and keep dependencies explicit.
- Keep domain code with its owning feature even when another feature needs it. Reserve common infrastructure and domain-neutral code needed by multiple features.

## Inside a feature

- A feature can start in a single file. Split out cohesive responsibilities as the feature grows. Keep helpers with their owner.
- Put child features in the parent's matching directory. Each child has its own name, such as `task_tracker/activities.rs`, and owns its internal modules.
- Use short, descriptive names for internal modules. Different features can use the same filename, such as `activities/service.rs` and `intervals/service.rs`. Repeat the owning feature's name only to resolve ambiguity or a naming conflict.
- Keep internal modules private. For example, declare `mod service;` in `activities.rs` and use `pub(super)` for items needed within `activities`. Expose child features through their parent's interface.

### File responsibilities

Use these roles when splitting a feature. Create only the files it needs. Keep types, errors, and helpers with the code that owns them.

- Feature root (e.g., `activities.rs`) — declare internal modules and expose the feature's interface.
- `handlers.rs` — handle incoming HTTP requests or gRPC calls. Keep feature-defined HTTP routes in the same file as their handlers. Check the request format, call the service, and map results and errors to protocol-specific responses and status codes.
- `client.rs` — build outgoing HTTP or gRPC requests, call external APIs through the application's transport, and decode responses.
- `consumer.rs` — decode incoming messages, validate their format, and call the service. Handle processing failures and broker-specific acknowledgments or Kafka offset commits according to the application's delivery policy.
- `producer.rs` — serialize outgoing messages, set keys and headers as needed, publish to the appropriate destination, and report delivery failures to the caller.
- `service.rs` — enforce business rules and coordinate operations, including transaction boundaries. Keep business decisions in pure functions that the service calls with the data it gathers.
- `repository.rs` — execute database queries, map rows to feature types, and perform writes. Use the same transaction for all steps of an atomic operation.
- `files.rs` — handle filesystem access, file formats, and I/O errors.

For example, if archived activities cannot be timed, the handler checks the ID format, the repository loads the activity, and the service rejects the start request if the activity is archived. The handler maps that rejection to an HTTP response.

### Multiple implementations of a role

Use short filenames by default. When a feature uses multiple protocols, brokers, or storage backends for the same role, prefix each filename for that role with the technology name.

- Handlers and clients — `http_handlers.rs` and `grpc_handlers.rs`, or `http_client.rs` and `grpc_client.rs`.
- Consumers and producers — `kafka_consumer.rs` and `rabbitmq_consumer.rs`, or `kafka_producer.rs` and `rabbitmq_producer.rs`.
- Repositories — `postgres_repository.rs` and `sqlite_repository.rs`.

Apply this rule independently to each role. A feature with HTTP and gRPC handlers and a single Kafka consumer still uses `consumer.rs`.

## Testing

- Separate pure logic from side effects. Keep database access, network calls, and system clock reads in the caller. Pass the values the logic needs as explicit arguments.
- Unit-test pure functions with fixed inputs and expected results.

### Test ownership and isolation

Place each test with the narrowest module responsible for its expected outcome, regardless of how the test triggers it. Split independent checks. Keep an integration scenario together when the interaction itself is the behavior under test.

- **Features** — Test domain behavior with the owning feature or child feature. Keep tests of parent-managed interactions between children with the parent. A feature test may use the main menu to leave a page and check whether a pending request stays active.
- **Shared components and infrastructure** — Test each component's own behavior, such as router history or menu keyboard navigation. Prefer domain-neutral inputs. If the API requires feature-specific values, treat them as opaque inputs and avoid changing the production API solely for test isolation.
- **Application composition and initialization** — Test how the application connects and configures its components. For example, verify which feature each main menu item opens or which router history mode the application selects at startup.
- **Shared contracts** — Keep tests of the contract itself with its definition. Test each consumer's or provider's use of the contract with that implementation.

Keep helpers and fixtures with their owning tests. Share them across features only when they are domain-neutral and needed by multiple features.

### Test suite review

- Whenever you add, edit, move, or remove a feature's tests, review its entire test suite, including unit and integration tests outside the edited files. For each test, check whether the expected behavior is still required and which regressions would go undetected without it.
- Look for duplicate scenarios among existing tests and before adding new ones. Compare preconditions, actions, and expected outcomes across test files and levels. Keep overlapping tests when they catch distinct failures, such as a broken business rule and an incorrect HTTP response.
- Reuse or extend existing coverage where possible. Within the requested scope, update outdated expectations and consolidate redundant tests without losing distinct coverage. Report obsolete or redundant tests outside that scope with their locations and reasons.

## Business feature documentation

- Write and maintain all business feature documentation in English.
- Start with a product area. Identify groups of behaviors that serve one business purpose, share closely related rules, and depend little on other groups (high cohesion, low coupling). Document each such business feature separately, regardless of module or crate boundaries.
- Keep one Markdown document per business feature in the project's root `docs/` directory, shared by client and server. For example, describe goal setting and progress tracking together in `docs/time-tracker/goals.md` when they share the same goal rules. Do not create a README for each module.
- Briefly explain the purpose, business rules, key conditions, outcomes, and exceptions. Omit implementation details and client/server breakdowns.
- When adding a business feature or changing its behavior, update the affected documents in the same change. Create any that are missing. Leave documentation untouched for internal changes that preserve behavior, even if a document is missing.

## Shared contracts

When crates share a contract, define its types once and group them by domain. Implementations may depend on the contract. Keep the contract independent of its consumers and leave UI state, persistence details, and business logic in the implementing crates. A dedicated contract crate is optional.
