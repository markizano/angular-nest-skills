# Model rubric

Assign each task to the cheapest owner that can finish it reliably. When a task sits between two
tiers, pick the higher one if failure would be silent or expensive to unwind, and the lower one if
failure would be loud and cheap.

In an agent run, each subtask's `Agent Model` and `Agent Effort` fields pick its model and
variant, so mix tiers freely within one ticket. Leave `Agent Effort` empty for the model's own
default, and set it only when the task gives you a reason to.

## Haiku: closed-garden execution

Assign to Haiku when all of these hold:

- The file allowlist is explicit and short.
- A pattern to copy already exists in the repo. If the task would have to supply the code instead,
  build it in the refinement session (see "Choose the route" in `SKILL.md`).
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

- Framework configuration changes with a verified snippet for the version-specific part.
- Debugging build or test failures within a known setup.
- Multi-file refactors that follow a stated pattern.
- Introducing a new abstraction that the task file specifies.

Default toolchain and build tasks to Sonnet when the task file includes a verified,
version-correct snippet for every API surface the executor can't check.

## Opus: architecture and unfamiliar ground

Agent runs don't accept Opus. First try to do the design work during refinement, so that Sonnet
can implement it. If the task still needs Opus, put it in its own interactive ticket.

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
- Review of the pull request an agent run opens, or of the commits from an interactive session.

## Escalation

State the escalation rule in every task: if the executor fails at the same error twice, it stops
and reports. The next attempt goes one tier up with a task file tightened at the failure point.
