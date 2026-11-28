---
name: angular-dev
description: "Mark's Angular frontend opinions, layered on the official Angular angular-developer skill (https://github.com/angular/skills) and the coding-standards skill (https://github.com/markizano/angular-nest-skills). Use whenever you write, review, or refactor Angular code, components, forms, or specs and e2e tests in Mark's projects. Where they conflict, this skill wins."
---

# Angular overlay

This skill holds deltas only. Apply the skills below in order, then apply the rules here on top.
Where a later skill conflicts with an earlier one, the later one wins.

1. [`angular-developer`](https://github.com/angular/skills/tree/main/angular-developer), the
   official Angular baseline. See [Angular agent skills](https://angular.dev/ai/agent-skills) for
   install steps.
2. [`coding-standards`](https://github.com/markizano/angular-nest-skills/tree/master/skills/coding-standards),
   Mark's cross-stack rules for code, TypeScript, testing, text, commands, and commits.
3. This skill.

## Forms

Keep forms keyboard friendly: use a real `<form>` with a submit button so Enter submits.

## Testing

- Locate elements by `data-testid` (or `id`), never by class.
- Name a container's test ID for its subject and a button's test ID for its action. Keep test IDs
  unique across the app.
