---
name: gx-commit-message
description: Explicit command to draft one concise Conventional Commit message from code changes. Run only when the user invokes gx-commit-message by name. A generic request for a commit message is insufficient.
---

# Gx Commit Message

Write all output in English. Do not edit files, stage changes, or commit.

## Inspect the changes

- Honor the requested diff, commit range, branch, paths, or staged snapshot. For staged changes, read the index even when the working tree differs. By default, include staged, unstaged, and untracked changes.
- Read enough context to understand the purpose of the changes. Review code only if separately requested.
- If the selection is empty, say so and stop. If it mixes unrelated changes, suggest splitting them before the message and focus the message on the main coherent change.

## Draft the message

Return exactly one commit message in a fenced text block. Keep warnings outside the block. Separate the header, optional body, and optional footer section with a blank line.

- **Header** — Write `type: summary` or `type(scope): summary`. Choose the most specific lowercase type, such as `feat` for a new feature or `fix` for a bug fix. Include a lowercase scope only when it clarifies the affected area. Use a short imperative summary without a trailing period.
- **Body** — Use brief bullets for significant changes that add context beyond the header. Skip minor details and file inventories. Omit the body if it would repeat the header.
- **Breaking changes** — For a confirmed compatibility break, put `!` immediately before the header colon and describe the break in the summary. Add a `BREAKING CHANGE:` footer only to explain an additional impact or a known migration step.
- **Issues** — Always use `Refs: #<number>`, even when the change resolves the issue. Take the number from the request or an unambiguous link to the changes, such as an issue ID in the branch name. Omit uncertain references.

### Example with both footers

```text
feat(cli)!: replace --out with directory-based output

- Derive file names from entry points
- Create missing parent directories

BREAKING CHANGE: Replace --out dist/app.js with --output-dir dist.
Refs: #123
```
