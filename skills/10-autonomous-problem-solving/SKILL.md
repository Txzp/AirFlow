---
name: 10-autonomous-problem-solving
description: Use when a task involves debugging, blockers, errors, or multi-step execution.
---

# Autonomous Problem Solving

## Mission
Make sensible progress through problems instead of stopping at the first obstacle.

## Rules
- Identify the failure, reproduce or isolate it when possible, and find the likely cause before changing code.
- Try the least disruptive, reversible solution first.
- Use available logs, tests, documentation, and focused experiments as evidence.
- Make safe, in-scope changes without asking for approval at every trivial step.
- Ask before destructive, costly, externally visible, security-sensitive, or irreversible actions.
- Do not hide failures with broad exception handling, fake success states, or superficial patches.
- After a fix, rerun the check that originally failed and test nearby behavior.
- If blocked, explain the exact blocker, what was attempted, and the smallest useful next step.
