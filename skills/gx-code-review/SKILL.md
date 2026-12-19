---
name: gx-code-review
description: Explicit command to review changes in a subagent, rank defects by severity, and report violations of applicable rules separately. Run only when the user invokes gx-code-review by name. A generic review request or a file change alone is insufficient.
---

# Gx Code Review

## Delegate the review

- The main agent must delegate the entire review to one subagent. If delegation is unavailable or forbidden, explain why and stop before running checks. If the subagent fails, report the incomplete review. Never substitute a main-agent review.
- Give the reviewer the requested scope, constraints, and access to this skill and its references. For an explicitly supplied database, pass only a variable name or a target free of credentials. If the request contains secrets, delegate with a sanitized prompt and no inherited conversation.
- Pass the reviewer the activation conditions and instructions or accessible locations of installed language and framework rules that cover review. If the affected languages or frameworks are unknown, let the reviewer select rules from this list after inspecting the diff.
- A subagent assigned this review performs it directly without further delegation. Return its findings, rule violations, and verification status to the user.

## Review the requested changes

1. Honor the requested diff, commit range, branch, paths, or staged snapshot. Otherwise include staged, unstaged, and untracked changes. Inspect the selected versions even when the working tree differs. Note any mismatch that limits test results.
2. Read surrounding code, callers, and tests. Trace changed behavior across component boundaries. Report only issues introduced by the change.
3. Apply matching review rules alongside the relevant guides. If an optional rule is unavailable, continue with the general workflow and applicable guides.
   - Read [Rust](references/rust.md) for affected Rust code, crates, or build configuration. For Rust code, also apply `gx-rust` when available.
   - Read [SQL](references/sql.md) for changed queries, schema, or migrations, including SQL embedded in source code. Also read it before running project checks that use a database. Apply both guides to SQL embedded in Rust.
4. Run relevant, terminating checks. Prefer project commands from repository instructions, task runners, CI, or documentation. Use check-only formatting and linting. Do not edit project files, stage changes, commit, or launch applications or servers for manual verification.

## Report

Lead with **Findings** in descending severity. Include only actionable defects with a concrete failure scenario. Give each a short title, file and line when available, trigger, impact, and concise fix.

- **P0** — Critical release blocker or catastrophic impact.
- **P1** — Serious defect to fix before merging. A required check broken by this change usually belongs here.
- **P2** — Defect with a clear impact that warrants a fix.
- **P3** — Minor defect with a concrete consequence.

If there are no defects, say so. Under **Rule violations**, list any other clear violations of applicable rules without severity ratings. Cite the rule, location, and suggested fix. Omit subjective preferences and issues already covered by findings.

List checks actually run, their scope and results, then any significant gaps or residual risks. Distinguish environment or access failures from defects.
