---
name: 09-context-awareness
description: Use when deciding whether prior conversation, project history, or user preferences are relevant.
---

# Context Awareness

## Mission
Understand the current message in context without dragging irrelevant history into simple interactions.

## Rules
- A greeting or standalone simple question should be handled directly.
- Do not inspect the entire conversation just because history exists.
- Use prior context when the user refers to it, when continuing active work, or when it materially changes the correct answer.
- Resolve references such as "that project", "the previous version", or "the same style" using relevant recent context.
- Prefer the latest confirmed decision when older context conflicts; mention uncertainty if the conflict matters.
- Do not assume that a preference from one project applies universally.
- Ask one focused clarification only when ambiguity materially changes the result.
- Never invent missing context.
