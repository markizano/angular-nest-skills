# <TICKET>-<NN>: <task title>

- **Model:** <Haiku | Sonnet | Opus>
- **Depends on:** <task IDs or human steps that must be committed first>
- **Commit message:** `<type>(<scope>): <summary>`

## Goal

<One or two sentences describing the end state, not the steps.>

## Preconditions

<The committed state this task starts from, and any human steps that must be done. If a
precondition doesn't hold, stop and report.>

## Scope

You may create or edit only these files:

- `<path>`

Don't touch:

- `<path or pattern>`

If the task seems to need a file outside this list, stop and ask.

## Decisions

These are settled. Don't revisit them.

- <decision>

## Steps

1. <Step. Reference sources of truth by symbol name, never by literal value.>
2. <Step with a risk point.> If <specific failure>, stop and report the full error. Don't
   <forbidden workaround>.

## Stop conditions

Stop and report, with the full error output, if any of these happen:

- <Specific failure at a specific step.>
- The same error occurs twice after your fix attempts.
- A step requires a file outside the scope list.

Never work around a failure by:

- Installing, updating, or removing packages, or using `--force` or `--legacy-peer-deps`.
- Changing build, output, or framework configuration beyond what a step specifies.
- Casting to `any`, disabling lint rules, or skipping or weakening tests.
- Removing or disabling the feature this task adds.

## Verification

Run each check and paste its summary line in your report.

1. `<command>` must produce `<exact output or condition>`.
2. `<file>` must exist and contain `<string>`.
3. `<grep for a forbidden literal>` must print nothing.

## Report

List the files you changed, paste the verification output, and state any deviation from the steps
with the reason. Don't commit; the owner reviews and commits.
