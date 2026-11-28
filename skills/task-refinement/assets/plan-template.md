# <TICKET>: <title> plan

## Summary

<Two or three sentences: what the work achieves and why it's split this way.>

## Sequence

Run the tasks in order. Review and commit each one before starting the next.

| # | Task | Owner | Depends on | Commit message |
| --- | --- | --- | --- | --- |
| 0 | <Human pre-step, if any> | Human | N/A | N/A |
| 1 | [<Task title>](<TICKET>-01-<slug>.md) | Sonnet | 0 | `<type>(<scope>): <summary>` |
| 2 | [<Task title>](<TICKET>-02-<slug>.md) | Haiku | 1 | `<type>(<scope>): <summary>` |

## Human steps

<Numbered list of every step the human performs, with exact commands where possible, and where
in the sequence each one happens.>

## Decisions

<Every decision settled during refinement, one line each. Task files repeat the ones they need.>

## Enforcement

<Harness permission rules and verification scripts that back the task files, for example:
deny dependency-install commands, require approval for edits to build config, a postbuild check
that fails when expected output is missing.>

## Out of scope

<Work deliberately excluded from this ticket, and where it goes instead.>
