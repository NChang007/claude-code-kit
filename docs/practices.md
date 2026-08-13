# Claude Code: Practices for Long Coding Sessions

Most advice for getting better code out of Claude Code is about adding things —
more instructions, more skills, more guardrails. On the current models that
advice is backwards. The highest-leverage moves are **deleting** instructions,
moving checks out of prose and into hooks, and giving the model real information
instead of adjectives.

If you're stuck in a write → review → fix loop, start at section 4.

---

## 1. Model and effort

### Models

| Model | $ / MTok (in–out) | Context | Reach for it when |
|---|---|---|---|
| `claude-fable-5` | 10 / 50 | 1M | Hardest reasoning, longest autonomous runs. Highest capability tier. |
| `claude-opus-5` | 5 / 25 | 1M | Default for agentic coding. Multi-file features, larger refactors. Half Fable's cost. |
| `claude-sonnet-5` | 3 / 15 | 1M | Near-Opus quality on coding at Sonnet cost. Good high-volume default. |
| `claude-haiku-4-5` | 1 / 5 | 200K | Simple, speed-critical tasks. Good subagent worker. |

Fable 5 is **above** Opus 5, not below it. If work feels like it's being missed
on Fable, the cause is almost never capability — see section 6.

### Effort — how to actually set it

This is a Claude Code flag, **not** something you put in the prompt.

```sh
# per session, at launch
claude --effort xhigh

# in session — saves as your default for new sessions
/effort
```

Valid values: `low`, `medium`, `high`, `xhigh`, `max`.

> **Gotcha:** an invalid value doesn't fail. It prints a warning and silently
> uses the default:
> `Warning: Unknown --effort value 'bogus' — ignoring it and using the default effort.`
> Easy to scroll past at session start and then wonder why nothing changed.

(`output_config.effort` is the equivalent **API** parameter, for code calling the
Messages API directly. Different surface — don't confuse the two.)

### Choosing a level

- **Start at `xhigh`** for coding and agentic work, `high` for other
  intelligence-sensitive work.
- **Then sweep downward.** On Opus 5, `low` and `medium` are unusually strong —
  often matching a prior model's `xhigh` at a fraction of the tokens. Effort
  defaults carried over from an older model are rarely right.
- **At `xhigh` or `max`, give output room.** Thinking and response share the
  token budget; a tight cap truncates mid-answer.
- **`max` can overthink.** Reserve it for genuinely hard, latency-insensitive
  problems.

> **Counterintuitive:** on Opus 5, lowering effort does **not** reliably shorten
> visible output — it changes thinking volume. If responses are too long, that's
> a prompting fix, not an effort fix. A short conciseness instruction cut
> user-facing length by roughly 20% in testing.

### Fast mode

Toggle with `/fast`. Available on Opus 5 and 4.8. Runs the same model at higher
output tokens/sec at premium pricing — it does **not** swap in a smaller model.
Rate-limited separately from standard Opus.

---

## 2. Delete before you add

Current models follow instructions literally. Text written to overcome an older
model's reluctance now over-applies, and specific outdated instructions actively
degrade output rather than merely wasting tokens.

### ❌ "Double-check your work" / "include a final verification step" / "use a subagent to verify"

Opus 5 verifies its own work unprompted. These cause **over**-verification, and
removing them costs no capability. Note this inverts a standard prompting best
practice — a prompt library that applies "ask it to self-check" uniformly needs a
carve-out here.

### ❌ Pressure language

`CRITICAL:`, `You MUST`, `NEVER`, `If in doubt, use X`, `Default to X`.

Causes over-triggering of whatever it points at. When several instructions are
all marked critical, the marker stops carrying information — and an anxious
prompt produces a hedging model. State the constraint once, plainly, with the
reason.

### ❌ "Be thorough. Don't be lazy. Don't stop early."

Current models are proactive by default. Pure noise.

### ❌ Forced cadence and word ceilings

"After every 3 tool calls, summarize progress." "Under 120 words."

The models narrate progress well on their own; forced cadence produces redundant
text. Numeric output caps starve reasoning on hard problems — re-express as
audience framing instead of a number.

### ❌ Step-by-step scripts for judgment work

`STEP 1: … STEP 2: …`

Prompts and skills written for prior models are often too prescriptive for
current ones and **reduce** output quality. State the goal, the constraints, and
how to verify. Keep numbered steps only where order is genuinely load-bearing —
destructive commands, auth flows, compliance sequences.

### ❌ "Think step by step" / `<scratchpad>` tags / "show your reasoning"

Thinking is a parameter now, not an incantation. Control depth with effort. On
Fable 5, asking it to reproduce its reasoning in the response can trigger a
refusal.

### ❌ "Delegate more to subagents" — on Opus 5 specifically

A direction change worth flagging. Opus 4.8 **under**-reached for subagents and
needed encouragement. **Opus 5 reaches for them freely** and needs a cap instead
— each subagent re-establishes context, re-explores, reports back, and then the
coordinator re-reads the report.

---

## 3. The pre-flight gate

The single most direct answer to "make it think before it codes." Put this in
`CLAUDE.md`. It obeys the rules above — no `MUST`, no "be thorough" — and it's
bounded so it doesn't become a planning ritual that burns half the turn.

```
Before writing or changing code, work through these and state your
answers briefly:

- Read the code you're changing, plus its callers and its existing
  tests. Say what's actually there rather than assuming.
- State the approach in two or three sentences, and name the error
  and edge cases it has to handle.
- Name the existing helpers, patterns, or utilities in this repo
  you'll reuse instead of writing new ones.
- Say what's out of scope for this change.
- Say what proves it works — which test or check, and whether that
  check exists yet.

Keep this to a few lines, not a document. Then write the code.
```

The last two bullets do the most work. **"What's out of scope"** heads off scope
expansion. **"What proves it works"** makes the model commit to a verification
target before it has sunk cost in an implementation.

### Three ways to make it fire

| Mechanism | How it fires | Reliability |
|---|---|---|
| `CLAUDE.md` | Always in context | Good — but one instruction competing with everything else; weakest deep into a long session |
| Plan mode | You approve a plan before any edit | Strongest gate, but you must be present to approve |
| `UserPromptSubmit` hook | Injected by the harness on every prompt | Non-optional; doesn't depend on the model remembering |

For interrupted / multitasking work, the hook is the right answer — same reason
the `Stop` hook matters.

---

## 4. Reducing review findings at the source

Assume the reviews are good and the findings are real. The goal is fewer of them
arriving, not a quieter review.

### Sort the findings — the fix differs completely

| Finding looks like | What it means | Where the fix belongs |
|---|---|---|
| Type errors, null checks, unused vars, signature mismatches, bad imports, dead code | The model had no ground truth while writing. A compiler would have caught it. | **Write time** — LSP + `PostToolUse` hook |
| "Doesn't handle case X", "wrong approach", "should use the existing helper", scope disagreements | Specification gap. The code answers a different question than intended. | **Before the first token** — front-load the spec |
| Recurring issues you've fixed before | Nothing is learning between sessions | **Enforcement** — lint rule, hook, or `CLAUDE.md` line |

### Move mechanical checks left

A type error caught by a review costs a full round trip: review runs → writes
report → you read it → model re-opens the file → edits → review runs again.

The **same** error caught by a `PostToolUse` hook costs one tool result — the
failure lands in the model's context *while the file is still in working memory*,
and it fixes in place before moving on.

> **The principle:** every check you run *after* the model hands back is a round
> trip. Every check you run *during* its turn is a tool call. Same check,
> order-of-magnitude difference in cost and elapsed time.

### Feed the review criteria forward

Your reviews are producing a specification, and it's being thrown away after each
fix. The model can't satisfy a bar it hasn't been shown.

If your CR reliably checks for certain things — error handling at boundaries, no
swallowed exceptions, tests alongside changes, specific repo patterns — those
belong in `CLAUDE.md` where the **write** step sees them. Right now they only
exist downstream of the code.

### Turn the loop into a ratchet

"Repeat and repeat and repeat" is the tell. A fresh problem each time is normal
iteration. Recurring means nothing is learning between sessions.

Any finding that shows up a third time should stop being a review finding:

- **A lint rule** — cheapest permanent fix if a linter can express it
- **A hookify hook** — exactly what it's built for: analyze the pattern, generate
  a rule that blocks it
- **A `CLAUDE.md` line** — for judgment calls a linter can't express

### General levers that need no enumeration

Ranked by breadth of effect:

1. **Effort on the write step.** Largest across-the-board delta, no analysis
   required. If you write at `medium` and review at `xhigh`, you've built a
   machine whose output is findings.
2. **LSP + `PostToolUse` typecheck.** Eliminates an entire *category* without
   naming a single instance. Not a rule the model follows — information it can't
   ignore.
3. **Delete whatever is degrading the prompt** (section 2). Subtraction, nothing
   to maintain.
4. **The generic pre-flight block** (section 3). Works without customization.
5. **Full spec in the first turn.** A complete task description up front
   measurably outperforms the same information across several turns.

> **Honest bound:** this gets you a much thinner review, not an empty one. A CR
> returning literally nothing usually means the bar drifted, not that the code
> became perfect. Aim for "two real findings," not zero.

---

## 5. Instruction blocks worth adding

For `~/.claude/CLAUDE.md` (global) or a project `CLAUDE.md` (scoped).

### Ground progress claims

Nearly eliminated fabricated status reports in testing on tasks designed to
elicit them.

```
Before reporting progress, audit each claim against a tool result from
this session. Only report work you can point to evidence for; if
something is not yet verified, say so explicitly. Report outcomes
faithfully: if tests fail, say so with the output; if a step was
skipped, say that; when something is done and verified, state it
plainly without hedging.
```

### Stop early turn-ending

```
Before ending your turn, check your last paragraph. If it is a plan, an
analysis, a question, a list of next steps, or a promise about work you
have not done ("I'll…", "let me know when…"), do that work now with
tool calls. End your turn only when the task is complete or you are
blocked on input only I can provide.
```

### Keep summaries readable

```
When you write the summary at the end, drop the working shorthand.
Write complete sentences. Spell out terms instead of abbreviating them.
Don't use arrow chains, hyphen-stacked compounds, or labels you made up
earlier — I don't have the context to decode them. Open with the
outcome: one sentence on what happened or what you found. Then the
supporting detail.
```

### Definition of done includes the checks

```
A task is not complete until the typechecker and the test suite both
pass. Run them yourself before reporting completion. If they fail, fix
and re-run — do not report the failure as finished work.
```

### Scope discipline

Reduced scope changes to near zero in testing, without producing excessive
clarifying questions.

```
Deliver what I asked for, at the scope I intended. Make routine judgment
calls yourself; check in only when different readings lead to materially
different work. If you conclude the ask is mistaken, say so in a sentence
and keep going with the task as asked. Finish the whole task — only
report completion when it's fully done. If you genuinely can't complete
something, do the rest and state plainly what's missing and why.
```

### Subagent cap — Opus 5

```
Subagents multiply cost and time. Delegate only when the payoff clearly
exceeds that overhead: large, genuinely independent, parallelizable work.
Do NOT use subagents for work you could finish in a handful of tool
calls, or for review and verification — verification belongs in your main
loop. If one subagent suffices, use one. Never exceed 20 in parallel.
```

### Conciseness

For a long `CLAUDE.md`, repeat a one-line reminder near the end — it measurably
helps.

```
<tone_preference>
Keep outputs reasonably concise.
</tone_preference>
```

> Every block above says what to do, not how hard to try. None contain `MUST`,
> `CRITICAL`, or "be thorough." That's deliberate — adding those would undo
> section 2.

---

## 6. Long-session failure modes

Documented model behaviors, not random flakiness. Each has a specific trigger and
fix — which is why generic "be more careful" instructions don't touch them.

| What you see | What it is | Fix |
|---|---|---|
| Turn ends with "I'll now run the tests" and no tool call. Looks finished; isn't. | Early stopping. Rare, appears deep into long sessions. | Turn-end block + `Stop` hook |
| Work reported as done that wasn't. | Unverified progress claims on long autonomous runs. | Progress-grounding block |
| Summary is dense shorthand — arrow chains, invented labels, undefined terms. | Readability drift after many tool calls. | Summary block |
| Suggests starting a new session, or trims its own work, citing context limits. | Context anxiety. Often triggered by a visible token countdown. | Don't surface token countdowns |
| Asks permission for trivial choices — naming, defaults, equivalent approaches. | Deliberateness. Pronounced on Opus 4.8. | Grant autonomy on small decisions; keep caution on destructive ones |
| Long narration of its own earlier mistakes; re-auditing correct work. | Self-correction narration on Opus 5. | Corrections instruction |
| Files it writes run much longer than needed. | Deliverable length on Opus 5 — separate from conversational verbosity. | Explicit deliverable-length instruction |

**If you multitask:** early stopping, unverified claims, and readability drift are
invisible unless you're watching. Context-switch away and return to a wrap-up
message, and all three arrive looking like success. That's the specific reason
enforcement beats instruction for interrupted work.

### Thinking-disabled sessions

Only relevant if you explicitly turn thinking off; it's on by default on Opus 5.
With `thinking: disabled`, two failures appear:

- **Tool calls written as plain text.** The model writes the call into its
  visible response instead of emitting a real tool-use block. The turn completes,
  the call never runs, no error is raised — and in an agentic loop the bogus text
  stays in history and skews later turns.
- **`<thinking>` tags leaking** into the visible response.

Fix for both: turn thinking back on and lower effort instead. If you can't — add
"You may say a brief sentence before using a tool", **delete** any don't-reason
instruction (it makes leakage worse), and use a generic "no internal or system
XML tags" rather than naming thinking tags.

---

## 7. Enforce it, don't ask for it

Anything checkable deterministically should not be an instruction. Instructions
compete for attention and degrade over a long session; a hook runs the same way
at hour six as at minute one.

Hooks live in `settings.json` and are executed by the harness, not by Claude.
That's the point — they don't depend on the model choosing to comply.

| Event | Use it for |
|---|---|
| `PostToolUse` | Matcher on `Edit\|Write\|MultiEdit` — lint or typecheck the moment a file changes, so errors surface immediately instead of in a review |
| `Stop` | Run typecheck / tests when the model tries to end its turn. The enforcement answer to early stopping and unverified claims. |
| `UserPromptSubmit` | Inject the pre-flight gate into every task |

Shape of a `Stop` hook in `~/.claude/settings.json`:

```json
"Stop": [
  {
    "hooks": [
      { "type": "command", "command": "/path/to/verify.sh" }
    ]
  }
]
```

Where `verify.sh` runs your project's real check — `npm test`, `pytest -q`,
`cargo check`, `tsc --noEmit` — and exits non-zero on failure.

**Don't hand-write these.** Install **hookify** and use `/hookify` to generate
hooks from a plain description of the behavior you want prevented. Or use the
**update-config** skill for direct `settings.json` edits.

```
/plugin install hookify@claude-plugins-official
```

> **Check what you already have.** Notification-style hooks — desktop alerts,
> terminal status lines, session-start banners — are common and useful, but they
> **verify nothing**. Read your `settings.json` before assuming you have
> coverage. A full set of hook entries that only fire notifications leaves every
> quality gate unguarded.

---

## 8. Give it information, not adjectives

"Be careful with types" is an adjective. A language server is information. The
second one works.

### Install a language server

The single highest-leverage change for code that misses things. LSP plugins give
the model real go-to-definition, find-references, and type checking instead of
grep-and-infer. They contain **no prompt text at all**, so there's nothing to
follow or ignore.

The plugin is only glue — **install the actual server yourself**:

| Plugin | Server | Install the server |
|---|---|---|
| `pyright-lsp` | Pyright | `pipx install pyright` |
| `typescript-lsp` | typescript-language-server | `npm i -g typescript-language-server typescript` |
| `rust-analyzer-lsp` | rust-analyzer | `rustup component add rust-analyzer` |
| `gopls-lsp` | gopls | `go install …/gopls@latest` |
| `ruby-lsp` | Shopify ruby-lsp | `gem install ruby-lsp` |
| `clangd-lsp` | clangd | LLVM release |
| `jdtls-lsp` | Eclipse JDT.LS | Eclipse snapshot |
| `php-lsp` | Intelephense | `npm i -g intelephense` |

Also available: `swift-lsp`, `kotlin-lsp`, `lua-lsp`, `csharp-lsp`.

### Give it a memory surface

Fable 5 performs notably better when it can write learnings somewhere for future
reference — even a plain markdown file. Tell it where, tell it to consult it in
future sessions, and give it a format:

```
Store one lesson per file with a one-line summary at the top. Record
corrections and confirmed approaches alike, including why they mattered.
Don't save what the repo or chat history already records; update an
existing note rather than creating a duplicate; delete notes that turn
out to be wrong.
```

### Front-load the task specification

Long-horizon performance depends heavily on how the task arrives. A complete
specification in one well-formed first turn measurably outperforms the same
information across several turns — in both quality and token efficiency.

Give the reason, not just the request:

```
I'm working on [larger task] for [who it's for]. They need [what the
output enables]. With that in mind: [request].
```

### Keep CLAUDE.md current

Project memory that has drifted is worse than none — the model follows stale
facts confidently. The **claude-md-management** plugin audits quality and
captures session learnings.

```
/plugin install claude-md-management@claude-plugins-official
```

---

## 9. Plugins vs skills

These get used interchangeably and aren't the same. Knowing which is which tells
you whether something can actually enforce anything.

| | Skill | Plugin |
|---|---|---|
| What it is | One folder with a `SKILL.md` | A package with a `.claude-plugin/` manifest |
| Contains | Instructions only | Any of: skills, slash commands, subagents, hooks, MCP servers, LSP registrations |
| Can execute | No | Yes — hooks and MCP servers run |
| Lives in | `~/.claude/skills/<name>/` | Installed from a marketplace |
| Install | Drop the folder in | `/plugin install <name>@<marketplace>` |

The practical consequence: **a skill can only ask.** If a behavior needs to
happen whether or not the model cooperates, you need a plugin carrying hooks — or
a hook you write yourself.

Three shapes, using real examples:

- **Mostly machinery** — `hookify` ships one skill alongside four slash commands,
  subagents, hooks, and supporting code. Its value is the executable part.
- **Mostly skill** — `claude-md-management` is one skill plus one slash command.
- **No prompt text at all** — `pyright-lsp` contains only a license and a readme.
  Its entire substance is a language-server registration in the marketplace
  manifest.

Anthropic's first-party plugins all live in a **single repository** under
`plugins/<name>` — there is no separate repo per plugin. Read the local copy at
`~/.claude/plugins/marketplaces/` before installing anything.

---

## 10. Setup order

Order matters — steps 1–3 change outcomes, and step 5 can undo them if done
first.

1. **Install a language server for your main language.**
   Highest signal-to-effort ratio here, and it doesn't interact with anything
   else.
   ```sh
   /plugin install pyright-lsp@claude-plugins-official
   pipx install pyright
   ```

2. **Write `CLAUDE.md` — deleting first.**
   Audit whatever you have for the patterns in section 2 and remove them. Then
   add the pre-flight gate (section 3) and the blocks you need (section 5). A
   short current file beats a long accreted one.
   ```
   ~/.claude/CLAUDE.md        # applies everywhere
   <project>/CLAUDE.md        # scoped to one repo
   ```

3. **Add two hooks — one during the turn, one at the end.**
   `PostToolUse` on `Edit|Write|MultiEdit` runs typecheck or lint the moment a
   file changes, so mistakes are fixed in place instead of surfacing in a review.
   `Stop` runs the test suite before the turn can end. Together these collapse
   the review loop.
   ```sh
   /plugin install hookify@claude-plugins-official
   /hookify
   ```

4. **Sweep effort on your actual work.**
   Start at `xhigh` for coding, then step down through `high` and `medium` and
   find where quality actually breaks. Most people never test this and leave real
   latency and cost on the table.

5. **Only now consider more skills.**
   Every skill adds instruction text competing for attention, and skills written
   for older models make current ones worse. Add one at a time, and only when it
   names a problem you actually hit.

---

*Model behaviors described here are documented characteristics of Fable 5,
Opus 5, Opus 4.8 and Sonnet 5 — not general LLM folklore. They differ by model
and change between releases. Re-check them when you move to a new model; a prompt
line that is load-bearing on one generation is dead weight on the next.*
