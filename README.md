# SocraticReview

**SocraticReview** (`socratic-review`) is an Agent Skill for **collaborative, comprehension-gated code review and paper review**, inspired by [Jane Street's `agent_skills` (`socratic-tutor`)](https://github.com/janestreet/agent_skills).

Most AI reviews fail at one of two extremes: either dumping a passive wall of `LGTM` prose that induces human rubber-stamping, or acting like a cold exam bot that quizzes the human without guiding them or catching deeper flaws itself. SocraticReview turns the agent into an **attentive, skeptical co-reviewer sitting beside you**: reading passage-by-passage together, actively hunting new defects as you trace each chunk, and refusing to recommend merge until **both** technical soundness and genuine human comprehension hold.

## Core Principles

1. **Explicit Work Ledger (State What Was Done)**
   Every review opens with a concrete ledger separating **Artifact / Agent Work** (exact architectural/state delta, design trade-offs, or claimed theorems/assumptions) from **Verification Trail** (exact tests run, call paths traced, derivations checked, plus the unverified surface).
2. **Macro Overview Before Micro Details (`Pillar 0`)**
   Before touching individual lines or equations, build a one-screen **Macro Overview Map**—including untouched upstream/downstream neighbors where silent contract breaks hide—and ground big-picture cognition first.
3. **True Side-by-Side Guided Co-Reading (Walk Through Before Questioning)**
   Instead of pasting raw code and immediately firing a quiz question, the agent bounds every chunk **by working-memory load (`<= 3–4` novel bindings/symbols, splitting out notation/type setup first on dense proofs or macros)** in causal/topological order: glossing unfamiliar terms upfront, marking 2–3 key beats (`<- [1]`, `<- [2]`), tracing `Entry -> Beats -> Exit`, zooming out every 3–4 chunks, and *then* asking **one focused Socratic question**.
4. **Live Collaborative Defect Discovery (Hunt Bugs Together While Protecting Attention)**
   Technical audit is never frozen in Phase 1. Before every chunk, the agent runs an adversarial skeptic pass—exhausting tool-based checks first on code (so lazy guesses never waste human attention), surfacing assumption/proof suspects (`[Sn: SUSPECT]`) for discussion on papers, offering to halt immediately if a confirmed `BLOCKING` defect invalidates downstream chunks, and tracking everything on a **`Live Findings`** board.
5. **Comprehension-Gated Merge Verdict (No Understanding or Open Suspects -> Do Not Merge)**
   Sign-off requires **Zero Blocking Findings $\land$ Zero Open Suspects $\land$ Human Comprehension (`>= 4/5` across overview + chunks + synthesis)**. If any gate fails, the agent explicitly outputs **`DO NOT MERGE`** (or **`HOLD SUBMISSION`**)—and treats persistent human cognitive overload as a `MAJOR` decomposition defect (`"simplify it"`).

```text
Artifact: PR #142 (WAL crash recovery)      comprehension: ████░░░░░░ 40%
Live audit: IN PROGRESS (0 blocking, 1 suspect) merge gate: DO NOT MERGE
Cursor:     Chunk 2/4 (recover.rs:19-63)    findings:      S1 under check
---------------------------------------------------------------------------
0. Macro overview & boundaries  [████████░░]  4/5  * verified
1. WAL frame & state invariant  [████████░░]  4/5  * verified (wal.rs:42-78)
2. Crash replay idempotency     [██████░░░░]  3/5  <- co-reading + S1 check
3. Lock-order & cancellation    [░░░░░░░░░░]  0/5  ! queued (sync.rs:105-144)
4. Fault-injection witness      [░░░░░░░░░░]  0/5  ! queued (tests/wal.rs:88)
---------------------------------------------------------------------------
Live Findings: [S1: SUSPECT] recover.rs:47 advances offset before fsync?
```

## Package Structure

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

Install globally for Antigravity:

```bash
cd /path/to/SocraticReview
mkdir -p ~/.gemini/config/skills
ln -s "$(pwd)" ~/.gemini/config/skills/socratic-review
```

## Claude Code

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

Paste the body of [`SKILL.md`](./SKILL.md) into a system or custom prompt, followed by the diff, PR, or paper you want to review together.

## Interactive Session Commands

During a Socratic Review session, you can say at any time:

- `"show progress"` / `"show map"` — render the Overview Map, Comprehension Map, `Live Findings` board, and Merge Gate status
- `"zoom out"` — step back from the current chunk and re-anchor in the Overview Map
- `"slow down"` / `"more detail"` / `"faster"` — adjust guided read-through granularity and chunk size
- `"flag this: <issue>"` — log a human-spotted defect or suspicion onto `Live Findings` and inspect it together
- `"harder"` / `"adversarial"` — raise target mastery to `5/5` with hostile concurrency, cryptographic, or peer-review attacks
- `"just tell me"` / `"explain this"` — get a direct trace (caps pillar at `2/5` until verified on a new edge case; does not bypass the merge gate)
- `"simplify it"` — ask the agent to refactor/split the code or rewrite the proof passage so it fits human working memory
- `"verdict now"` — emit the immediate Work Ledger + `Live Findings` + Comprehension Gate verdict (`DO NOT MERGE` if any gate is unmet)
- `"save review state"` / `"resume review:"` — pause and resume across sessions with ledger, overview map, cursor, scores, and open findings intact

## Prior Art & Attribution

Inspired by [Jane Street's `agent_skills` (`socratic-tutor`)](https://github.com/janestreet/agent_skills), adapted from general topic tutoring into side-by-side guided co-reading, live collaborative defect discovery, attention-window pacing, and comprehension-gated merge verdicts for code reviews and academic paper reviews.
