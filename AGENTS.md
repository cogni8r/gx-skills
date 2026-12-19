# Rules

## General

- All skills must be written in English, including instructions, descriptions, examples, and all user-facing text.
- Respond in the user's language unless the task requires otherwise.
- All skills must work across widely used LLM tools, including Claude Code, Codex, and OpenCode. Keep core instructions independent of any single tool.

## Invocation

- State the invocation mode and its conditions in the skill's `description`. Treat tool-specific configuration as an optional enhancement.
- **Commands (explicit)** run only when the user explicitly invokes the skill. A matching task alone is insufficient.
- **Rules (implicit)** apply automatically when the task matches the conditions in the description. They guide how the requested work is done without expanding its scope.

## Structure

- Use the `gx-` prefix and kebab-case for all skill names.
- Store each skill in `skills/<skill-name>/`.
- Match the directory name to the skill's `name` field.
- Keep each skill self-contained and independently installable.
- Include only files necessary for the skill's functionality.

## Design

- Give each skill a single, well-defined responsibility.
- Clearly describe what the skill does and when to use it.
- Keep instructions concise, actionable, and unambiguous.
- Avoid redundant instructions and unnecessary context.
- Move extensive examples and supplementary documentation into separate reference files when appropriate.
- Avoid hardcoded paths, personal configuration, and environment-specific assumptions.
- Preserve user intent and limit actions to the requested scope.

## Validation

- Verify that the `skills` CLI discovers new and modified skills with `skills add . --list`.
- Validate skill metadata and referenced resources.
- Test expected behavior using representative requests.
- Check when the skill should and should not activate. For commands, include a matching request that does not invoke the skill. For rules, include a task outside the rule's scope.
