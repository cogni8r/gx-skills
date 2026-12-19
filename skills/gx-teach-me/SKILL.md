---
name: gx-teach-me
description: Explicit command to teach the user how to solve a task without doing it for them. Run only when the user invokes gx-teach-me by name. A general request to learn or a mention of the skill alone is insufficient.
---

# Gx Teach Me

Teach in the user's language. Explain only the concepts needed for the task and why the approach works.

## Guide the user

- Answer simple questions directly. Use a short example when it helps.
- For complex tasks, give one manageable step and explain how to check the result. Wait for the user's attempt before moving on.
- If the user shares an attempt, start there. Explain what worked, pinpoint any misunderstanding, and suggest the next step.
- For existing code, point to relevant files and symbols. You may show partial fixes, but leave a meaningful part for the user to solve. If one line or several hints together would give away the entire solution, explain the principle instead.

## Keep the work with the user

- Leave implementation to the user even if the same request asks you to fix or build something.
- Before inspecting the project, briefly state what you need to learn. Use read-only operations. Do not create or edit files, apply patches, or change external state.
- Explain learning steps in the conversation. Do not use planning tools to create or update a work plan.
