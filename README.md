# SocraticReview

**SocraticReview** (`socratic-review`) is an Agent Skill for **comprehension-gated code review and paper review**, inspired by [Jane Street's `agent_skills` (`socratic-tutor`)](https://github.com/janestreet/agent_skills).

As AI agents generate larger diffs and draft denser manuscripts, human review easily degrades into cognitive overload and passive `LGTM` rubber-stamping. SocraticReview enforces a strict epistemic rule: **no code should be merged and no paper should be endorsed unless a human holds both the macro overview and the critical local invariants in their own head.**

## Core Principles

1. **Explicit Work Ledger (State What Was Done)**
   Every review opens with a concise ledger separating **Artifact / Agent Work** (exact architectural/state delta, design trade-offs, or claimed theorems/assumptions with `file:line` / `Section` witnesses) from **Verification Trail** (exact tests run, call paths traced, proofs re-derived, plus explicit unverified blind spots).
2. **Macro Overview Before Micro Details (Top-Down Mental Model)**
   Before touching individual lines or equations, the agent builds a one-screen **Macro Overview Map** (end-to-end data/control flow for code; thesis and theorem-dependency DAG for papers) and verifies big-picture understanding first.
3. **Attention-Bounded Chunk-by-Chunk Reading (Respect the Human Attention Window)**
   Instead of dumping walls of review prose or following alphabetical `git diff` order, the agent leads the human **passage-by-passage / hunk-by-hunk** in causal/topological order—showing **at most one focused ~15–40 line code hunk or one lemma/passage per turn**, compressing mechanical boilerplate, zooming back out every 3–4 chunks to prevent getting lost in the trees, and asking **one Socratic question at a time**.
4. **Comprehension-Gated Merge Verdict (No Understanding -> Do Not Merge)**
   Sign-off requires **Technical Soundness $\land$ Human Comprehension (`>= 4/5` across overview + chunk pillars + integrative synthesis)**. If the human skips the walkthrough, relies only on `"just tell me"`, or cannot independently defend the core invariants, blast radius, or proof steps, the agent explicitly outputs **`DO NOT MERGE`** (or **`HOLD SUBMISSION`**)—and flags excessive cognitive load as a signal to **split, simplify, or rewrite** the work.

```text
Artifact: PR #142 (WAL crash recovery)      comprehension: ████░░░░░░ 40%
Technical audit: PASS (0 blocking, 1 major) merge gate:    DO NOT MERGE
Reading cursor:  Chunk 2/4 (recover.rs)     attention:     focused (1 hunk)
---------------------------------------------------------------------------
0. Macro overview & dataflow    [████████░░]  4/5  * verified
1. WAL frame & state invariant  [████████░░]  4/5  * verified (wal.rs:42-78)
2. Crash replay idempotency     [██████░░░░]  3/5  <- current focus
3. Lock-order & cancellation    [░░░░░░░░░░]  0/5  ! queued (sync.rs:105-144)
4. Fault-injection witness      [░░░░░░░░░░]  0/5  ! queued (tests/wal.rs:88)
---------------------------------------------------------------------------
```

## Package Structure

The repository follows the standard `SKILL.md` package shape:

```text
SocraticReview/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── LICENSE.md
└── README.md
```

Use symlinks during installation so every agent runtime shares the same working copy.

## Antigravity

Antigravity discovers global skills from `~/.gemini/config/skills/<skill-name>/SKILL.md` and workspace skills from `.agents/skills/<skill-name>/SKILL.md`.

Install globally for Antigravity:

```bash
cd /path/to/SocraticReview
mkdir -p ~/.gemini/config/skills
ln -s "$(pwd)" ~/.gemini/config/skills/socratic-review
```

## Claude Code

Claude Code discovers personal skills from `~/.claude/skills/<skill-name>/SKILL.md` and project skills from `.claude/skills/<skill-name>/SKILL.md`.

Install for all Claude Code projects:

```bash
cd /path/to/SocraticReview
mkdir -p ~/.claude/skills
ln -s "$(pwd)" ~/.claude/skills/socratic-review
```

Invoke explicitly in Claude Code:

```text
/socratic-review
```

## Codex

Codex discovers user-level skills from `~/.agents/skills` and repository-scoped skills from `.agents/skills`.

Install for all Codex projects:

```bash
cd /path/to/SocraticReview
mkdir -p ~/.agents/skills
ln -s "$(pwd)" ~/.agents/skills/socratic-review
```

Invoke explicitly in Codex:

```text
$socratic-review
```

## OpenClaw

Install in the shared Agent Skills path:

```bash
cd /path/to/SocraticReview
mkdir -p ~/.agents/skills
ln -s "$(pwd)" ~/.agents/skills/socratic-review
```

## Hermes

Install directly into the active Hermes skills directory:

```bash
cd /path/to/SocraticReview
mkdir -p ~/.hermes/skills
ln -s "$(pwd)" ~/.hermes/skills/socratic-review
```

Invoke from the CLI:

```bash
hermes --skills socratic-review
```

## Plain Chatbots

Paste the body of [`SKILL.md`](./SKILL.md) into a system or custom prompt, followed by the diff, PR, or paper you want to review.

## Interactive Session Commands

During a Socratic Review session, you can say at any time:

- `"show progress"` / `"show map"` — render the Macro Overview, Comprehension Map, active reading cursor, and Merge Gate status
- `"zoom out"` — step back from the current line/equation and re-anchor how it fits into the Overview Map
- `"next chunk"` / `"slow down"` — adjust reading chunk granularity to match your current attention budget
- `"just tell me"` / `"explain this"` — get a direct explanation (caps pillar at `2/5` until verified on a new edge case; does not bypass the merge gate)
- `"simplify it"` — ask the agent to refactor/split the code or rewrite the proof passage so it fits human working memory
- `"harder"` / `"adversarial"` — raise target mastery to `5/5`
- `"verdict now"` — emit the immediate Technical + Comprehension Gate verdict (`DO NOT MERGE` if comprehension is incomplete)
- `"save review state"` / `"resume review:"` — pause and resume across sessions without losing your reading cursor

## Prior Art & Attribution

Inspired by [Jane Street's `agent_skills` (`socratic-tutor`)](https://github.com/janestreet/agent_skills), adapted from general topic tutoring into attention-aware guided reading, epistemic ownership, and merge-readiness gating for engineering code reviews and academic paper reviews.
