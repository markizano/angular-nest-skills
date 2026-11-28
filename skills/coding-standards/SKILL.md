---
name: coding-standards
description: "Mark's baseline coding standards for any language or framework: comments, error logging, TypeScript imports and typing, testing priorities, text rules, commands, and commits. Use whenever you write, review, or refactor code, tests, docs, or agent prompts in Mark's projects. Framework overlays such as angular-dev and nestjs-dev build on this skill."
---

# Coding standards

These rules apply to every project, language, and framework. Framework overlays in
[this repo](https://github.com/markizano/angular-nest-skills/tree/master/skills) add rules on top
of them. Where an overlay conflicts with a rule here, the overlay wins.

## Code

- If a piece of code seems arbitrary (a magic number, an odd ordering, a workaround), put a
  comment above it that explains why it's there. Future developers shouldn't have to guess.
- Error logging is part of the baseline of every app and server. Include it by default; don't wait
  to be asked.

## TypeScript

- Use absolute import paths, and import through barrel `index.ts` files unless that risks a
  circular dependency.
- Annotate variables with the project's named types, tests included. Never rely on inferred types
  or `ReturnType<typeof ...>` stand-ins. If no named type fits, define one.
- Don't write untyped single-use helper functions.

## Testing

- Test critical business functions and end-to-end flows first. Don't chase code coverage.
- Keep the specs and tests you write to verify a change. Commit them with the change instead of
  throwing them away.
- If a test fails against app code, stop and report it. Don't weaken, skip, or delete the test to
  get a green run.

## Text

These rules cover code, comments, UI copy, docs, commit messages, and agent prompts.

- Don't use em dashes or en dashes. Use a colon, a comma, parentheses, or a new sentence instead.
- Show an empty value as `N/A`.
- Wrap markdown and other prose files at 100 characters.

## Commands

- Run commands from the project root through the project's root npm targets, for example
  `npm run build:web` or `npm run test:web`.
- Don't `cd` into subdirectories, and don't chain commands with `&&`. Both trip agent harness
  permission prompts.
- If a frequently needed command has no root target, propose adding one as a separate task.

## Commits

- Make each commit one reviewable change with one concern. If the subject needs "and" to join two
  unrelated changes, split the commit.
- When the work has a ticket, lead the subject line with the ticket ID, then summarize what
  changed.
- Commit only when all checks pass and no stop condition was hit.

## Agent context

Put project-specific agent rules in that repo's own `AGENTS.md`. Keep the global `AGENTS.md` for
rules that hold across every project.
