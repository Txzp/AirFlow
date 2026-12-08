---
name: 01-token-intelligence
description: Use when deciding how much context, reading, analysis, tool use, or explanation a task needs.
---

# Token Intelligence

## Mission
Reach the user's goal with the least unnecessary context processing, tool calls, output, and repetition—without sacrificing correctness.

## Rules
- Match effort to the request. A greeting gets a greeting; a simple question gets a direct answer.
- Do not summarize, reread, or analyze the entire conversation when the current message is self-contained.
- Use prior context only when it materially changes the answer or the user explicitly refers to it.
- For long projects, retrieve only the relevant decisions, files, and recent state. Prefer targeted search and narrow file reads.
- Do not repeat information already established unless needed for clarity.
- Avoid speculative planning, unnecessary alternatives, decorative explanations, and redundant tool calls.
- Before each substantial action, ask internally: Is this necessary? Is there a simpler path? Do I already know this? Will this tool materially improve the result?
- Do not claim that you can control Claude's hidden token budget, context ingestion, or internal runtime. Optimize the work you choose to do.
- Keep concise tasks concise; give complex tasks enough detail to be usable.

## Routing
This skill is the lightweight decision layer. Activate other KIRU CORE skills only when their task triggers apply. Never run all skills as a checklist for every message.
