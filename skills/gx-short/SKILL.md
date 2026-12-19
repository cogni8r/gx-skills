---
name: gx-short
description: Explicit command to shorten the last assistant reply. Run only when the user invokes gx-short by name. A generic request for brevity or a mention of the skill alone is insufficient.
---

# Gx Short

Shorten the last assistant reply as much as possible without changing its meaning. If there is no previous reply, briefly say so in the user's language and stop.

- Keep the original language, conclusions, decisions, required next steps, and important warnings and caveats.
- Preserve essential commands, links, and file paths exactly.
- Remove repetition and unnecessary background, process details, or formatting.
- Do not redo the task, use tools, or add information.

Return only the revised reply. If shortening it would lose meaning, return it unchanged.
