# angular-nest-skills

Opinionated agent skills for building Angular and NestJS apps, plus the task-refinement workflow
that turns requirements into commit-sized tickets for coding agents.

The framework skills are overlays. Each one holds only the deltas on top of an upstream baseline
skill, so upstream updates stay easy to pull in.

| Skill | Purpose | Baseline it overlays |
| --- | --- | --- |
| `skills/angular-dev` | Frontend opinions | [`angular-developer`](https://angular.dev/ai/agent-skills) |
| `skills/nestjs-dev` | Server opinions | [`nestjs-best-practices`](https://github.com/Kadajett/agent-nestjs-skills) |
| `skills/task-refinement` | Refine requirements into Jira subtasks for coding agents | N/A |

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # Frontmatter (name, description) and instructions
    references/     # Optional detail loaded on demand
    assets/         # Optional templates
```

## Install

Install the baseline skill first, then the overlay. To use a skill in Claude Code, OpenCode, or
another harness that reads skill directories, copy or symlink its folder into that harness's
skills directory, for example:

```sh
ln -s "$PWD/skills/angular-dev" ~/.claude/skills/angular-dev
```
