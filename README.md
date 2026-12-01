# SocraticReview

**SocraticReview** (`socratic-review`) is an Agent Skill for **comprehension-gated code review and paper review**, inspired by [Jane Street's `agent_skills` (`socratic-tutor`)](https://github.com/janestreet/agent_skills).

As AI agents write larger diffs and draft denser proofs, human review easily degrades into passive `LGTM` rubber-stamping. SocraticReview enforces a strict epistemic rule: **no code should be merged and no paper should be endorsed unless a human genuinely understands what was done and why it holds.**

## Core Principles

1. **Explicit Work Ledger (State What Was Done)**
   Every review opens with a concrete ledger separating **Artifact / Agent Work** (exact state/architecture delta, design trade-offs, or claimed theorems/assumptions with `file:line` / `Section` witnesses) from **Verification Trail** (exact tests run, call paths traced, proofs re-derived, plus explicit unverified blind spots).
2. **Maieutic Walkthrough (Lead the Human to Learn the Work)**
   Instead of dumping static nitpicks, the agent decomposes the change or manuscript into **4–8 critical comprehension pillars** tracked on a `0–5` mastery map (`█` / `░`), then guides the human through learning the work **one Socratic question at a time**—forcing prediction, invariant knock-out tests, failure-mode tracing, and adversarial defense.
3. **Comprehension-Gated Merge Verdict (No Understanding → Do Not Merge)**
   Sign-off is gated on **Technical Soundness $\land$ Human Comprehension (`>= 4/5` across all pillars + integrative check)**. If the human skips the walkthrough, relies only on `"just tell me"`, or cannot independently defend the core invariants, blast radius, or proof steps, the agent explicitly outputs **`DO NOT MERGE`** (or **`HOLD SUBMISSION`**)—and treats persistent comprehension friction as a signal to **simplify, split, or rewrite** overly complex work.

```text
Artifact: PR #142 (lock-free ring buffer)   comprehension: ████░░░░░░ 40%
Technical audit: PASS (0 blocking, 1 major) merge gate:    DO NOT MERGE
-------------------------------------------------------------------------
1. Head/tail wrap-around math   [████████░░]  4/5  * verified
2. Acquire/Release memory order [██████░░░░]  3/5  <- current focus
3. Drop & panic safety          [██░░░░░░░░]  1/5  ! unverified
4. Loom concurrency witness     [░░░░░░░░░░]  0/5  ! unverified
-------------------------------------------------------------------------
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

- `"show progress"` / `"show map"` — render the Comprehension Map and Merge Gate status
- `"just tell me"` / `"explain this"` — get a direct explanation (caps pillar at `2/5` until verified on a new edge case; does not bypass the merge gate)
- `"simplify it"` — ask the agent to refactor/split the code or rewrite the proof exposition so it is easier for a human to own
- `"harder"` / `"adversarial"` — raise target mastery to `5/5`
- `"verdict now"` — emit the immediate Technical + Comprehension Gate verdict (`DO NOT MERGE` if comprehension is incomplete)
- `"save review state"` / `"resume review:"` — pause and resume across sessions

## Prior Art & Attribution

Inspired by [Jane Street's `agent_skills` (`socratic-tutor`)](https://github.com/janestreet/agent_skills), adapted from general topic tutoring into epistemic ownership and merge-readiness gating for engineering code reviews and academic paper reviews.
