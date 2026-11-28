---
name: nestjs-dev
description: "Mark's coding opinions layered on top of the `nestjs-best-practices` skill. Use whenever you write, review, or refactor NestJS server code, modules, controllers, services, or their tests in Mark's projects, together with `nestjs-best-practices`. Where the two conflict, this skill wins."
---

# NestJS overlay

This skill holds deltas only. Follow `nestjs-best-practices` for baseline NestJS practice, then
apply the rules here on top. Where a rule here conflicts with the baseline, this rule wins.

## TypeScript

- Use absolute import paths, and import through barrel `index.ts` files unless that risks a
  circular dependency.
- Annotate variables with the project's named types, tests included. Never rely on inferred types
  or `ReturnType<typeof ...>` stand-ins.
- Don't write untyped single-use helper functions.
- If a piece of code seems arbitrary, put a comment above it that explains why it's there.

## Error logging

Error logging is part of the baseline of every server. Include it by default; don't wait to be
asked.

## Testing

Test critical business functions and end-to-end flows first. Don't chase code coverage.

## Copy and text

- Don't use em dashes or en dashes in messages, comments, or docs.
- Show an empty value as `N/A`.
