---
name: gx-rust
description: Implicit rule for idiomatic Rust. Apply automatically when writing, fixing, refactoring, or reviewing Rust code, including tests. Skip explanation-only requests and tasks outside Rust code.
---

# Gx Rust

Follow the surrounding crate's conventions. Apply these practices only to the requested changes. For review-only requests, assess the changes against these practices without editing files.

## Code style

- Separate standalone `if` and `match` expressions, loops, multiline function calls, and other multiline expressions from adjacent steps with a blank line. Keep call chains and related `if`/`else` branches together. Leave no blank lines between arms of the same `match`.
- Use a blank line to separate `return` or a block's final expression from preceding statements.
- Give every named function a short `///` doc comment describing its purpose, an important condition, or a side effect. For tests, describe the scenario being checked.

## Ownership and allocation

- Borrow data when a function only needs a temporary view. Take ownership when the function consumes the value or needs to keep it.
- If borrows conflict, try narrowing their scope. Move values you no longer need. Clone when both the original and a separate owned value are needed.
- Prefer `&str` and `&[T]` for read-only views. Avoid collecting into a temporary `Vec` when the next operation accepts an iterator.

## Errors and panics

- Handle expected failures through the crate's existing error types. Use `?` to propagate errors and add context where it helps the caller act.
- Reserve `unwrap()` and `expect()` for tests or established invariants. When the invariant is subtle, use `expect()` to explain why it holds.

## API and compatibility

- Keep APIs concrete until a trait or generic parameter simplifies a real use case. Preserve existing public contracts unless the task calls for a change.
- Check the standard library and existing dependencies before adding a crate.
- Choose syntax, APIs, and dependencies compatible with the project's minimum supported Rust version (MSRV) and edition.

## Async and unsafe code

- Keep blocking work off async executor threads. Use the project's async APIs or its runtime's blocking facilities.
- Release locks before `.await` unless the lock supports async use and the operation requires holding it across suspension.
- Prefer safe APIs. Keep necessary `unsafe` blocks small and document how the surrounding code satisfies each safety precondition.
