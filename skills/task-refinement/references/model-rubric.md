# Model rubric

Assign each task to the cheapest owner that can finish it reliably. When a task sits between two
tiers, pick the higher one if failure would be silent or expensive to unwind, and the lower one if
failure would be loud and cheap.

## Haiku: closed-garden execution

Assign to Haiku when all of these hold:

- The file allowlist is explicit and short.
- A pattern to copy already exists in the repo, or the task file supplies the exact code.
- Every decision is already made.
- No dependency, toolchain, build-config, or infrastructure changes.
- Verification is deterministic, and a failure is obvious.

Typical work: components that follow an existing component, copy and content edits, data entries
in an established config shape, generator scripts from a spec, test updates for a known change.

Haiku's failure modes under pressure: it copies literal example values, silences type errors with
casts, installs or changes dependencies to get past errors, misattributes errors and "fixes" the
wrong code, downgrades the goal and reports success, and claims tests passed without output.
Every Haiku task file must guard against these (see `task-writing-rules.md`).

## Sonnet: judgment inside an established architecture

Assign to Sonnet when the task needs reasoning across several files or reading error output, but
the architecture and approach are decided:

- Framework configuration changes with verified reference code in the task file.
- Debugging build or test failures within a known setup.
- Multi-file refactors that follow a stated pattern.
- Introducing a new abstraction that the task file specifies.

Default toolchain and build tasks to Sonnet when the task file includes verified, version-correct
reference code for every API surface.

## Opus: architecture and unfamiliar ground

Assign to Opus when the task requires designing, not just implementing:

- Architecture or execution-model changes where the approach isn't fully specified.
- Toolchain integration where the correct API for the installed version is uncertain and must be
  researched, or where failure modes are subtle.
- Cross-cutting changes that touch many subsystems.
- Security-sensitive work.
- Any task Sonnet failed twice at the same point.

## Human

Assign to the human:

- Dependency installation and resolution, and lockfile repair.
- Production and server configuration outside the repo.
- Secrets, credentials, and account access.
- Irreversible actions or actions with real-world side effects.
- Final review of each commit before the next task starts.

## Escalation

State the escalation rule in every task: if the executor fails at the same error twice, it stops
and reports. The next attempt goes one tier up with a task file tightened at the failure point.
