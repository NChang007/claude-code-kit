# claude-code-kit

A Claude Code skill that gets defects caught at write time instead of in review.

If your sessions look like *write → review → find issues → fix → repeat*, the
problem usually isn't code quality. Verification is happening a layer too late,
and nothing in the loop is learning between runs. This is a workflow that moves
the checks earlier.

Built as a variant of Anthropic's [`feature-dev`](https://github.com/anthropics/claude-plugins-official)
plugin, with four changes described below.

---

## Install

Drop two files into your Claude Code config:

```sh
git clone https://github.com/NChang007/claude-code-kit.git
cd claude-code-kit

mkdir -p ~/.claude/skills ~/.claude/commands
cp -r skills/feature-build ~/.claude/skills/
cp commands/build.md ~/.claude/commands/
```

That's it. The skill **auto-triggers** on coding intent — "add", "build",
"implement", "fix", "refactor", "migrate". You can also force it with `/build`.

### Optional but recommended

The workflow's verification phase runs your project's real typechecker and test
suite. It's far more effective alongside a language server, so the model has
type information while writing rather than only after saving:

```sh
/plugin install pyright-lsp@claude-plugins-official     # or your language
pipx install pyright
```

`feature-dev` is also recommended — this skill uses its `code-explorer` and
`code-reviewer` agent types, with a documented fallback to built-in `Explore`
agents if it isn't installed:

```sh
/plugin install feature-dev@claude-plugins-official
```

---

## The workflow

| Phase | What happens | Stops for you? |
|---|---|---|
| 1 — Explore | 2–3 parallel subagents map the codebase and return the files worth reading | no |
| 2 — Brief | Findings, every ambiguity as a question, 2–3 approaches, a recommendation, scope, and what will prove it works | **yes, once** |
| 3 — Criteria & failing test | Acceptance criteria written down, then a test that's confirmed to fail for the right reason | no |
| 4 — Implement | Main loop writes the code, following the chosen approach and existing conventions | no |
| 5 — Verify | Real typecheck/lint/tests run first; then 3 fresh-context reviewers over the diff; then triage | no |
| 6 — Report | Claims audited against tool results, written for someone who watched none of it | no |

One gate. Answer the brief, walk away, read the report.

---

## What's different from `feature-dev`

**Four blocking gates collapsed into one.** The original stops for approval at
clarifying questions, architecture choice, before implementation, and again at
review findings. That's built for someone sitting at the keyboard. Here
everything you need to decide arrives in a single Phase 2 message, and "your
call" is explicitly handled so it doesn't bounce back for a second confirmation.

**Deterministic verification added.** The original's quality phase is three
model-based reviewers and nothing else — no typecheck, no test run. Phase 5 here
runs the project's real commands *before* any review agent is launched, and
re-runs after fixes. Tool output is evidence; a model's recollection of having
written correct code isn't.

**Test order inverted.** New Phase 3 writes acceptance criteria and a failing
test *before* implementation, with an explicit instruction not to stub the thing
under test into existence. A test written afterward encodes whatever the code
happens to do — including its bugs. Writing it first is what stops the model
certifying its own mistake.

**Severity filter removed.** The original's reviewers filter to "only
high-priority issues that truly matter," which suppresses findings below their
bar — current models follow that instruction literally, so measured recall drops
even when bug-finding improves. Here reviewers are briefed for *coverage*
(report everything with confidence and severity) and triage happens separately
in the main loop against a concrete bar: incorrect behavior, test failure,
security, or data loss.

**Kept:** subagents read and review, the main loop writes. Reading is what fills
a context window; writing is what needs one. Code that comes back from a
subagent as a written summary can't be reviewed, only believed.

---

## Design notes

The prose deliberately avoids `CRITICAL:`, `MUST`, `NEVER`, and "be thorough."
Current Claude models follow instructions literally, and emphasis written to
overcome an older model's reluctance now causes over-triggering. Constraints are
stated once, plainly, with the reason attached.

The one exception is the skill's `description` field, which carries heavy
trigger vocabulary on purpose. Skills fire by model judgment and tend to
*under*-trigger — routing text is the legitimate place for calibrated urgency,
unlike behavioral text.

There's a scope guard at the top of the skill so it scales down: single-line
fixes, typos, renames, and fully-specified changes get done directly rather than
running six phases on a two-line change. `/build` overrides it.

Longer reasoning behind all of this is in [`docs/practices.md`](docs/practices.md).

---

## License

MIT
