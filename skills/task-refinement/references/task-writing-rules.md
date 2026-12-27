# Task writing rules

Each rule prevents a specific executor failure.

## Never put literal data values in a task

If a value exists in the code (a phone number, a price, a URL, a name), reference its source:
"build `telephone` from `OfficeInfo.phone`". Don't add the value as an example in parentheses.
Executors copy literals verbatim and hardcode them, breaking the single source of truth. When a
value doesn't exist yet, state that the task creates it and where it lives.

## Place stop conditions at the point of risk

A "stop and ask" rule in the preamble loses to a verification step that says "the build must
pass." Put the stop condition inside the step where the executor is likely to get stuck, and
repeat it in the "Stop conditions" section. Name the specific actions that are forbidden as
workarounds: changing the output mode, removing config, disabling a feature, installing packages,
using `--force` or `--legacy-peer-deps`, casting to `any`, skipping or weakening tests.

## Never make "passes" the goal on its own

Pair every "build passes" or "tests pass" requirement with the evidence that proves the goal was
met, not just that the command exited zero. For example: "the build output reports
`Prerendered 4 static routes`", not "the build succeeds". An executor will make a command succeed
by removing what makes it fail.

## Supply a snippet only for surfaces the executor can't verify

For version-specific framework APIs, bootstrap files, and config keys, verify the correct form
against current documentation during refinement and put that snippet in the task. Leave the rest of
the code to the executor: a task that carries the finished change should be built in the refinement
session instead (see "Choose the route" in `SKILL.md`). Branch on
version when the installed version is uncertain: "If `@angular/core` is 20.3.0 or later, use
this form; otherwise, use this one."

## State the root cause of any previous failure

In a follow-up task, explain what actually broke and what did not. Executors misattribute errors
and tear out working code. Naming the real cause keeps them from "fixing" the wrong thing.

## Define scope as an allowlist

List the files the task may create or edit. List the files it must not touch. For Haiku, anything
not on the allowlist is out of scope; if the task seems to need another file, the executor stops
and asks.

## Require evidence in the report

Require the executor to paste the summary lines of each verification command. Don't accept
"tests pass" without the output. This catches claims made after a command timed out.

## Write for a cold reader

The executor sees only the task file and the repo. Don't reference the refinement conversation,
earlier drafts, or "as discussed." Repeat the decisions each task needs, even if another task
file also states them.

## Keep Haiku tasks short

A Haiku task file should fit on a screen or two. If it needs long background, the task is
probably too big or belongs to a stronger model.
