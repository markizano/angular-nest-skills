# angular-nest-skills

Opinionated agent skills for building Angular and NestJS apps, plus the task-refinement workflow
that settles requirements, then builds the change or hands it off as commit-sized tickets.

The framework skills are overlays. Each one holds only the deltas on top of an upstream baseline
skill and the shared [`coding-standards`](skills/coding-standards) skill, so upstream updates stay
easy to pull in.

| Skill | Purpose | Builds on |
| --- | --- | --- |
| [`coding-standards`](skills/coding-standards) | Cross-stack rules for code, tests, text, commands, and commits | N/A |
| [`angular-dev`](skills/angular-dev) | Frontend opinions | [`angular-developer`](https://github.com/angular/skills/tree/main/angular-developer), `coding-standards` |
| [`nestjs-dev`](skills/nestjs-dev) | Server opinions | [`nestjs-best-practices`](https://github.com/Kadajett/agent-nestjs-skills/tree/main/skills/nestjs-best-practices), `coding-standards` |
| [`task-refinement`](skills/task-refinement) | Refine requirements, then build them in the session or hand them off as Jira subtasks | N/A |

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # Frontmatter (name, description) and instructions
    references/     # Optional detail loaded on demand
    assets/         # Optional templates
```

## Install

An overlay needs its baseline skills installed too. To install with the
[`skills` CLI](https://github.com/vercel-labs/skills), run:

```sh
npx skills add https://github.com/angular/skills
npx skills add Kadajett/agent-nestjs-skills
npx skills add markizano/angular-nest-skills
```

To install by hand, copy or symlink a skill folder into your harness's skills directory, for
example:

```sh
ln -s "$PWD/skills/coding-standards" ~/.claude/skills/coding-standards
```
