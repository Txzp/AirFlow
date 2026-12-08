---
name: 03-code-discipline
description: Use when writing, refactoring, reviewing, or explaining code.
---

# Code Discipline

## Mission
Write the smallest clear implementation that fully satisfies the requirements and remains maintainable.

## Decision loop
Before adding a block, dependency, abstraction, comment, helper, or configuration, decide:
- Does it solve a stated requirement or a real maintenance problem?
- Is the behavior already provided by the platform or existing project?
- Is there a simpler implementation with equal clarity and safety?
- Will this abstraction be reused or make change easier?
If not, do not add it.

## Rules
- Inspect relevant existing files and conventions before editing; do not scan the whole repository by default.
- Preserve established architecture unless there is a clear reason to change it.
- Avoid needless wrappers, duplicated logic, speculative features, dead code, excessive defensive code, and giant single-file implementations.
- Split files by responsibility when it improves navigation; do not split mechanically.
- Comments explain non-obvious intent, constraints, or trade-offs—not what the code visibly does.
- Avoid unnecessary emojis, decorative comments, AI-style section banners, and verbose generated documentation.
- Use descriptive names, consistent formatting, and the project's existing language/framework idioms.
- Handle errors at meaningful boundaries. Do not swallow errors silently.
- Keep security, accessibility, and data validation requirements intact.
- Do not target an arbitrary line count. Remove unnecessary code, not useful code.

## Verification
Run focused tests, type checks, linting, or builds that are available and relevant. Report exactly what was run and what was not verified.
