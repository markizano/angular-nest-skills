---
name: "task-refinement"
description: "Evaluate requirements, a ticket, or a draft prompt headed for a coding agent or harness (OpenCode, Claude Code, Codex, Cursor, Aider), find the assumptions an executor model would make, and break the work into commit-sized Jira subtasks under the parent ticket, each sized for the cheapest model that can do it reliably (Haiku, Sonnet, Opus, or the human). Use this skill whenever the user invokes /task-refinement, hands over a prompt or requirements \"to give to Haiku/Sonnet/an agent\", asks what a model will assume before running a task, asks which model should handle some work, or wants a large change split into smaller commits or subtasks, even if they don't say \"refine\"."
---

# Task refinement

Turn raw requirements into a sequenced plan of small, closed tasks that an executor model can
finish without making decisions it isn't equipped to make. The output is a refined parent ticket
plus one Jira subtask per commit. An executor session works the parent and descends into its
subtasks in key order while the user reviews the final result, not each change.

The skill exists because handing a broad prompt to a harness produces unexpected results:
executor models, especially small ones, fill every gap with a guess, silently downgrade the goal
when they hit a blocker, and report success anyway. Refinement moves every decision out of the
executor and into this review, where the user can see and approve it.

## Workflow

Run these phases in order. Don't create subtasks until phase 3 is done and the user has answered
the open questions.

### Phase 1: Intake

Collect what you need before judging anything:

- The requirements, ticket, or draft prompt.
- The codebase, or the relevant slice of it. Read the actual files the requirements touch. Treat
  every claim in the requirements ("I've created this file", "this is already installed") as
  unverified until you see it in the code.
- The target harness, its current version, and the models available to it. Look the version up
  now (see "Harness version" under phase 4); don't take it from a handoff file, an earlier
  ticket, or memory.
- The agent context files the executor loads: the user's global `~/.opencode/AGENTS.md` and the
  repo's `AGENTS.md` (or `CLAUDE.md`, `CONTRIBUTING.md`). Know what they already say, because
  tickets never repeat it (see "What a subtask leaves out").
- How the code is deployed. Production topology (reverse proxies, static hosting, containers) is
  where requirements most often collide with reality, and it's rarely in the repo.
- Other open tickets that touch the same files. Search the project for unfinished tickets and
  subtasks, read their descriptions, and check whether their specs or changes contradict this
  work. If one does, sequence this ticket after it, link it as a blocker, and make this ticket's
  first subtask update what the other one leaves behind.

If the codebase isn't available, say which conclusions depend on it and ask for it or for the
specific files.

### Phase 2: Evaluate

Find every place where an executor would have to guess. Check each category in
`references/evaluation-checklist.md`. Verify framework and tool APIs against current
documentation for the exact installed version, using web search when available; don't rely on
memory for version-specific APIs, config keys, or CLI flags.

Also run these three checks. Each one let a ticket through that stopped its executor
(KIZANO-152 and KIZANO-153):

- **Behavior changes against existing tests.** For every subtask that changes behavior, read
  each existing test in the files it touches, and record in the subtask whether that test stays
  as is or changes, and how. An executor that meets a failing test the ticket didn't name either
  stops or weakens the test.
- **Decisions against every entry point.** Trace each decision through every path into the code
  it governs (each caller, event handler, and timer), not only the method you're writing. A rule
  enforced in one path and skipped in another reads as done and isn't.
- **Duplicated controls against the layer each test hits.** When a proxy, gateway, or framework
  setting duplicates an app check (a body-size cap, a rate limit), find out which layer each test
  request passes through. Point the test at the layer it proves, and assert on something only
  that layer returns, such as its error message.

Report findings to the user, grouped by severity:

1. **Blocking:** architecture or deployment decisions the requirements don't make, and anything
   that will break the build or production.
2. **Mismatches:** the requirements contradict the repo or each other.
3. **Underspecified:** the executor will invent a value, a structure, or a location.

For each finding, state what the executor would likely do and what you recommend instead. End
with a numbered list of questions. Iterate until the questions are resolved. Record settled
decisions as you go; they become the parent ticket's "Decisions" section.

When a question asks the user to approve a new type, or a change to an existing one, write out
each type in full before the question: the declaration as it will be committed (every field
with its type, value lists, and doc comments), the file it goes in, when each nullable field is
null, and why no existing type fits. The user can't approve a type from its name, so a question
that only names the types gets denied and costs a round trip.

### Phase 3: Decompose

Apply the operators in `references/decomposition-operators.md` to split the work. The core rule:
**one task equals one reviewable commit with one concern.** If a task's commit message needs
"and" to join two unrelated changes, split it.

Then order the tasks so each one starts from a committed, green base, and assign a model to each
using `references/model-rubric.md`. Pull out anything that belongs to the human (dependency
resolution, production config, secrets, anything irreversible) as explicit human steps, placed in
the sequence where they must happen.

Present the proposed breakdown as a short table (task, model, depends on, commit message) and get
the user's approval before creating subtasks. When the user's answers to the open questions only
reshape a breakdown they've already seen, proceed without asking again.

### Phase 4: Create the subtasks

Deliver the work in Jira through the Atlassian connector. Never deliver task files in chat or as
markdown files in the repo's `prompts/` folder, and don't ask the user how to deliver. If the
connector isn't available, say so and suggest connecting it.

1. Rewrite the parent ticket's description: one model and harness line, background (keep the
   user's own context), goal, decisions, out of scope, and acceptance criteria. Don't add a
   subtask table, a sequence list, or instructions for working the subtasks: the Jira API gives
   the executor the subtasks, and the global AGENTS.md says how to work them.
2. Create one subtask per task with the project's subtask issue type, the parent set, and the
   parent's labels and assignee. Its description holds only the sections the task needs, in
   this order: Goal, Scope, Decisions, Steps, Stop conditions, Verification, the commit subject
   line, and Report.
3. Create the subtasks one at a time in execution order, so their keys ascend. Each commit
   subject leads with that subtask's own key. Predict the next key from the project's latest
   issue, check it against each create response, and edit the description if it differs.
4. Link any blocking ticket found during intake with a "Blocks" link.
5. If there's no ticket yet, create the parent first, in the project the work belongs to.

The harness can't yet give a subtask its own model: one session, usually Haiku, runs the parent
and all its subtasks. Size every subtask for that model. If a piece needs a stronger tier, put
it in a separate parent ticket assigned to that model, or give it to the human.

Size each subtask to its model. Haiku tasks are closed gardens: an explicit file allowlist,
every decision pre-made, exact code for any API surface Haiku can't verify, and deterministic
verification. Sonnet and Opus tasks can carry more context and judgment, but still state the
decisions, the task's stop conditions, and the verification.

When a subtask supplies exact code and the repo is available, apply that code in the workspace
and run the subtask's tests, plus the existing tests in the files it touches, before you create
the subtask. Install dependencies if they're missing. If the code can't run there, tell the user
and name which checks you did by reading instead.

Follow the writing rules in `references/task-writing-rules.md`. They encode the specific ways
executor models fail, and each rule prevents one.

#### What a subtask leaves out

The executor's context already holds the global and repo AGENTS.md files. A ticket that repeats
them buries the task in clutter. Keep each subtask as close to just the task as possible:

- No "Rules for this session", "Forbidden workarounds", or preamble about how to work a ticket.
- No generic stop conditions (baseline failures, a test that fails against app code, the same
  error twice, a file outside Scope). Only the risks specific to this task go under "Stop
  conditions", at the step where the executor is likely to hit them.
- No baseline steps, staging commands, `git status` checks, or the repo's standard verification
  targets. "Verification" holds only the task-specific commands and their expected output.
- No commit body or staging list: give the subject line, and the AGENTS.md commit rules cover
  the rest.
- No "Report" section unless the task needs something beyond the summary, verification lines,
  and commit hash that AGENTS.md already asks for.

The template files in `assets/` and the rules in `references/task-writing-rules.md` predate this.
Where they call for a generic forbidden-workarounds list, an evidence-in-the-report rule, or
stop conditions in a preamble, leave those out. If a rule the task depends on is missing from the
AGENTS.md files, propose adding it there instead of writing it into the ticket.

#### Harness version

The user's OpenCode auto-updates, so any version copied forward from an earlier ticket is likely
stale. Before writing a harness version into the parent ticket:

1. Look up the current release. For OpenCode 2.x, run `npm view @opencode/cli version` (the
   npm registry is reachable from the workspace shell). The `opencode-ai` package is the old 1.x
   line, so don't use it. If the shell can't reach npm, search the web for the latest
   `anomalyco/opencode` release.
2. Write that version, for example `Harness: OpenCode-2.3.0.`
3. If the lookup fails, write `Harness: OpenCode-<check: opencode --version>` and tell the user
   which lookup failed. Never guess or reuse an old version.
4. If the version you found differs from the one in the user's handoff or conventions file, say
   so in your hand-over message so they can update that file.

Then summarize in a few lines: the subtask keys in order, what each one does, and the human
steps. Also recommend the harness-level enforcement that the tasks rely on (permission
denials, verification scripts), because instructions alone don't stop a model that has decided
to route around them.

## After execution

If the user brings back a session log or diff from a task run, evaluate it against the subtask:
which instructions were followed, which were violated, and whether the violation came from the
executor or from an ambiguity in the ticket. Own ambiguities in your own tickets plainly.
Then create a follow-up subtask that fixes the regressions, with tighter guardrails at the exact
point where the executor went wrong. If a model failed a task twice at the same point, reassign
the follow-up one tier up.