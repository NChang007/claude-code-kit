---
name: feature-build
description: Use BEFORE writing or editing code — whenever implementing a feature, fixing a non-trivial bug, refactoring, migrating, or making a multi-file change. Triggers on "add", "build", "implement", "fix", "refactor", "migrate", "wire up", "make it do X", "why doesn't X work" against a codebase. Runs explore → one decision gate → failing test → implement → deterministic verification → fresh-context review, so defects are caught at write time instead of in review. Skip only for single-line edits, typo fixes, renames, and read-only questions.
metadata:
  type: workflow
---

# Feature build

A coding workflow that stops for the user exactly once. Everything before that
point is investigation; everything after runs to completion. Assume they answer
the brief in Phase 2, walk away, and read the final report cold with none of the
context built up along the way.

Track the phases with TodoWrite so a long run is legible from outside.

## When this applies

Use the full form for non-trivial work: a new feature, a bug whose cause isn't
obvious, a refactor, anything touching more than one file, anything where intent
has to be guessed at.

Scale down for small work. A one-line fix, a typo, a rename, or a change the
user has already fully specified should just be done and reported. Six phases on
a two-line change wastes everyone's time. The phases below are the full form,
not a minimum — use judgment about how much of it a given task earns.

## How to use subagents here

Subagents read and critique. You write the code.

Reading is what fills a context window; writing is what needs one. Send
exploration and review out to subagents and keep authorship in the main loop.
Don't delegate implementation — code that comes back as a written summary can't
be reviewed, only believed.

Brief each subagent completely the first time. They see none of the main
conversation, so every task needs its own file paths, constraints, and the shape
of the report wanted back. Launch parallel agents in a single message so they
run concurrently. Keep spawn counts low; each one costs a round trip and a
re-briefing.

## Phase 1 — Explore

Launch 2–3 `feature-dev:code-explorer` agents in parallel, each on a different
angle: features similar to this one, the architecture of the area being changed,
and the conventions and test patterns already in use. (If that agent type isn't
installed, use `Explore` agents.)

Ask each for the 5–10 files most worth reading. Then read those files directly —
the agents narrow the search space, but understanding of the code about to
change should be first-hand.

## Phase 2 — The brief

This is the only gate. Put everything the user needs in order to decide into a
single message:

- **What you found.** A few lines on the existing pattern this should follow.
- **Every ambiguity, as a concrete question.** Edge cases, error handling, scope
  boundaries, backward compatibility, anything underspecified. Ask them all now
  — there's no second chance, and a question skipped here becomes a defect
  later.
- **Two or three viable approaches**, each in a sentence or two with its
  trade-off.
- **A recommendation**, and why it fits this specific task.
- **What you're treating as out of scope.**
- **What will prove it works** — which check or test, and whether it exists yet.

Then wait. Once the user answers, run everything else without stopping.

If they say "your call" or leave a question unaddressed, take your own
recommendation and proceed rather than asking again.

## Phase 3 — Acceptance criteria, then a failing test

Write down what "done" means as concrete criteria before writing any
implementation.

Where the change is testable, write the test first, run it, and confirm it fails
for the right reason. A test written after the implementation encodes whatever
the code happens to do, including its mistakes — writing it first is what keeps
you from certifying your own bug. Don't stub or mock the thing under test into
existence just to make something pass.

Where a failing test isn't practical, say so and name what will be checked
instead.

## Phase 4 — Implement

Follow the approach the user picked and the conventions found in Phase 1.

Reuse what already exists rather than adding parallel helpers. Keep the change
scoped to what Phase 2 settled. If the agreed scope turns out to be wrong
mid-implementation, say so in a sentence and continue with the agreed scope
rather than quietly widening it.

## Phase 5 — Verify

**Deterministic checks first.** Find the project's real commands — npm/pnpm
scripts, Makefile, `pyproject.toml`, `Cargo.toml`, `go.mod`, whatever it uses —
and run the typechecker, linter, and test suite. Fix what they report and re-run
until they pass. Their output is evidence; recollection of having written
correct code isn't.

**Then fresh-context review.** Launch 3 `feature-dev:code-reviewer` agents in
parallel over the diff: one on correctness and edge cases, one on conventions
and reuse, one on security and failure modes. Brief them for coverage rather
than filtering:

> Report every issue you find, including ones you're uncertain about or consider
> low-severity. Don't filter for importance — a separate pass will do that. For
> each finding give file:line, the concrete failure it causes, your confidence,
> and a severity estimate.

**Then triage.** Fix anything that would cause incorrect behavior, a test
failure, a security problem, or data loss. Everything else goes in the report as
noted-but-not-fixed. Re-run the checks after fixing.

## Phase 6 — Report

Before writing this, look at the last thing you were about to say. If it's a
plan, a question, or a promise about work not yet done, do that work now instead
of describing it.

Audit each claim against a tool result from this session. If a check passed, say
so and show its output. If something is unverified, say that plainly. If a step
was skipped, name it and why.

Then write for someone who watched none of it:

- One sentence on what now works that didn't before.
- What changed, by file, in plain language.
- Decisions made that the user didn't explicitly approve.
- Findings noted but not fixed.
- Anything that couldn't be verified.

Complete sentences. Spell terms out. No arrow chains and no shorthand invented
along the way — the reader doesn't have the context to decode it.
