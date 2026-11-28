---
name: angular-dev
description: "Mark's coding opinions layered on top of the `angular-developer` skill. Use whenever you write, review, or refactor Angular frontend code, components, forms, or specs and e2e tests in Mark's projects, together with `angular-developer`. Where the two conflict, this skill wins."
---

# Angular overlay

This skill holds deltas only. Follow `angular-developer` for baseline Angular practice, then apply
the rules here on top. Where a rule here conflicts with the baseline, this rule wins.

## TypeScript

- Use absolute import paths, and import through barrel `index.ts` files unless that risks a
  circular dependency.
- Annotate variables with the project's named types, tests included. Never rely on inferred types
  or `ReturnType<typeof ...>` stand-ins.
- Don't write untyped single-use helper functions.
- If a piece of code seems arbitrary, put a comment above it that explains why it's there.

## Error logging

Error logging is part of the baseline of every app. Include it by default; don't wait to be asked.

## Forms

Keep forms keyboard friendly: use a real `<form>` with a submit button so Enter submits.

## Testing

- Test critical business functions and end-to-end flows first. Don't chase code coverage.
- Locate elements by `data-testid` (or `id`), never by class.
- Name a container's test ID for its subject and a button's test ID for its action. Keep test IDs
  unique across the app.

## Copy and text

- Don't use em dashes or en dashes in UI copy, comments, or docs.
- Show an empty value as `N/A`.
