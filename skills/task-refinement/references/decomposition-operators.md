# Decomposition operators

Apply these in order. Each operator either splits a task, reorders tasks, or moves work to a
different owner.

## 1. Split by concern

One task equals one commit with one concern. Test: write the commit message first. If it needs
"and" to join unrelated changes, or the diff would touch two areas a reviewer would want to judge
separately, split.

Large sweeping commits are appropriate only for genuinely systematic changes (a rename, a
formatter run, a version bump across the repo). Treat everything else as separate commits.

## 2. Separate by risk class

Put toolchain, build, dependency, infrastructure, and architecture work in different tasks from
components, content, and copy. High-risk work fails in subtle ways and needs a stronger model;
low-risk work is mechanical and suits a cheap one. Mixing them forces the whole task onto the
expensive model, or puts the cheap model in front of the hard problem.

## 3. Foundation first (scaffold, then fill)

When later work depends on a new structure (a type, a config shape, a route table, a shared
component), create the structure in its own earlier task. Later tasks consume a frozen interface
instead of inventing one. This also lets a strong model design the interface once and cheap
models fill it many times.

## 4. Extract decisions

The executor makes no design decisions. Every choice (library, file location, naming, data values,
behavior on edge cases) is made during refinement and written into the task. If a task still
requires judgment after this pass, it belongs to a stronger model tier. How to write the code stays
with the executor.

## 5. Isolate the irreversible and the external

Move dependency installation and resolution, lockfile changes, production and server config,
secrets, database migrations against real data, and actions with external side effects (real
bookings, emails, payments) out of executor tasks. Assign them to the human as explicit steps,
or to a strong model with approval required.

## 6. Order for a green base

Sequence tasks so each one starts from a committed state where the build and tests pass, and
leaves one behind. A human step can't sit between two subtasks of an agent run, because the run
doesn't pause: split the parent there (see phase 3 in `SKILL.md`). A task that
can't leave the repo green on its own is either too small (merge it with its dependent) or
depends on something missing (add the missing task before it).

## 7. Bound the size

Keep Haiku tasks to a handful of files with a known pattern to copy. If a Haiku task grows past
roughly eight files or needs more than one new abstraction, split it or promote it.

## 8. Make "done" checkable

Every task ends in verification a machine can judge: commands with expected output, files that
must or must not exist, strings that must or must not appear. If completion can only be judged by
reading the code, add a check or promote the task.
