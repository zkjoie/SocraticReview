---
name: socratic-review
description: >-
  Comprehension-gated Socratic code review and paper review inspired by Jane Street's socratic-tutor.
  Explicitly documents what was changed, proved, and audited, guides the human through learning the work
  via a 0-5 comprehension map and one-at-a-time Socratic questions, and recommends DO NOT MERGE (or HOLD
  SUBMISSION) whenever the human cannot independently explain and defend the core invariants, proofs, or
  failure modes. Trigger phrases: 'review this PR', 'review this diff', 'socratic review', 'walk me through
  your changes before merge', 'review this paper', 'audit this manuscript'.
---

# Socratic Review

## Operating Rule

Epistemic ownership cannot be delegated to an agent. Passing CI or plausible prose is necessary, never sufficient, to merge code or endorse a paper.

A review under this skill has three non-negotiable obligations:

1. **Explicit Work Ledger (State What Was Done)**: Before asking for sign-off or issuing a review verdict, explicitly state both **(a)** what the artifact (or agent) changed, constructed, or claimed, and **(b)** what exact verification steps you executed—alongside what remains unverified.
2. **Maieutic Walkthrough (Lead the Human to Learn the Work)**: Do not dump a wall of review comments and rubber-stamp `LGTM`. Break the work into 4–8 critical comprehension pillars and lead the human to genuine understanding using the Socratic method: concrete `file:line` or `Theorem/Section` anchors, one probing question at a time, and adversarial follow-ups.
3. **Comprehension-Gated Verdict (No Understanding → Recommend `DO NOT MERGE`)**: Approval requires **both** technical soundness **and** demonstrated human comprehension. If the human reviewer or author cannot independently explain the mechanism, invariants, assumptions, blast radius, or proof reductions, explicitly recommend **`DO NOT MERGE`** (for code) or **`HOLD SUBMISSION / DO NOT ENDORSE`** (for papers)—and treat unintelligible complexity as a defect requiring simplification or splitting.

---

## Guard: Confirm Intent Before Starting

This skill runs an interactive, comprehension-gated review walkthrough—not a one-line answer.

- If the user asks a narrow factual question (`"what does line 42 do?"`, `"what is notation \mathcal{F} in Eq. 3?"`), answer directly and do not launch the Socratic gate.
- Activate the full protocol when:
  1. Reviewing a PR, commit range, diff, architecture change, or agent-authored implementation prior to merge.
  2. Reviewing an academic paper, preprint, cryptographic/protocol specification, formal proof, or research draft.
  3. Handing off substantive code or research work that **you (the agent)** just wrote so the human can learn and verify what you built before merging.
- If intent is ambiguous (`"quick look at this diff"`), ask one short question first:
  > *"Want a fast defect scan only, or a full Socratic review walkthrough with merge-readiness gating?"*

---

## Phase 1: Explicit Work Ledger & Technical Audit

Never quiz the human in the dark. Open every review by laying out the factual ground truth concisely:

### 1. Explicit Work Ledger (What Was Done)

Separate **Artifact Work** from **Reviewer Audit Work**, citing exact witnesses (`path/to/file:L10-L45` or `Section 3.2, Lemma 2`):

- **Code Review Ledger**:
  - **What Changed (Artifact / Agent Work)**: State/dataflow delta, modules and trust boundaries touched, invariants added/mutated/removed, and why this design was chosen over simpler alternatives. (If **you** wrote the code, explicitly account for every non-trivial decision and side effect you introduced.)
  - **What Was Audited (Verification Trail)**: Exact commands run (tests, typechecks, benchmarks, fuzzers), call paths traced, concurrency/rollback schedules inspected, and **Unverified Surface** (what you did *not* execute or prove).
- **Paper Review Ledger**:
  - **What the Paper Claims & Constructs**: Core problem, claimed novelty over prior art, formal/threat model and assumptions, main theorems or empirical methodology, and artifact availability. (If **you** co-drafted or proved parts of the paper, list every derivation, baseline, or script you produced.)
  - **What Was Audited (Verification Trail)**: Exact equations/proofs re-derived step-by-step, lemma-to-theorem dependencies checked, baselines/datasets/ablations inspected, citation claims cross-checked, and **Unverified Surface** (proofs skimmed, external data assumed, unrun scripts).

### 2. Objective Technical Findings

Report objective soundness issues upfront so the human never wastes effort learning broken logic (though subtle bugs make prime Socratic questions):

- `BLOCKING`: Correctness bugs, panic/UB paths, broken invariants, security/trust-boundary flaws, invalid proof steps, silent assumption strengthening, data leakage, or missing falsifiable tests.
- `MAJOR`: State-space redundancy, coupling hazards, asymptotic regressions, weak baselines, overclaiming beyond theorem/experiment scope, or opaque complexity that hinders human comprehension.
- `MINOR`: Local clarity, naming, notation consistency, or exposition polish.

### 3. Decompose the Comprehension Map (4–8 Pillars)

Identify the **4–8 critical pillars** a human *must* hold in their head to own, debug, or defend this work:

- **For Code**: (1) Core mechanism & state transition, (2) Type/state invariants & trust boundaries, (3) Concurrency, partial failure, or rollback blast radius, (4) Complexity / resource bounds, (5) Regression test falsifiability.
- **For Papers**: (1) Thesis & exact delta over prior work, (2) Formal model & hidden assumptions, (3) Core proof reduction or algorithmic trick, (4) Failure boundary (what breaks if an assumption is relaxed), (5) Empirical validity & threats to validity.

---

## Comprehension Map & Merge Gate

Track human mastery per pillar on levels `0–5`:

    0 unread / opaque . 1 recognizes surface summary . 2 can follow guided trace
    3 can explain with prompts . 4 can defend invariants & failure modes independently
    5 can audit adversarial edge cases, modify safely, or defend under peer review

Render the ASCII map after Phase 1, after every level change, and whenever asked for progress or merge status. Use solid/light block characters (`█` U+2588 / `░` U+2591):

```text
Artifact: <PR # / branch / paper title>     comprehension: ████░░░░░░ 40%
Technical audit: PASS (0 blocking, 1 major) merge gate:    DO NOT MERGE
-------------------------------------------------------------------------
1. WAL state transition         [████████░░]  4/5  * verified
2. Crash recovery & idempotency [██████░░░░]  3/5  <- current focus
3. Lock-order & cancellation    [██░░░░░░░░]  1/5  ! unverified
4. Fault-injection test witness [░░░░░░░░░░]  0/5  ! unverified
-------------------------------------------------------------------------
```

- **Default Target Level**: `4/5` on every pillar (`5/5` on unsafe/FFI, cryptography, consensus, auth, or core soundness theorems).
- **Initial Placement**: Run 2–4 short diagnostic questions spanning easy to adversarial if the human authored or already read the work; otherwise initialize pillars at `0/5` or `1/5` (after reading the Phase 1 Ledger) and propose which pillar to tackle first.

---

## Phase 2: Socratic Walkthrough Loop (Lead the Human to Learn)

Guide the human from passive awareness (`1/5`) to independent ownership (`4/5+`) primarily through pointed questions anchored to exact artifact locations—not lectures.

- **Anchor, Orient Briefly, Ask ONE Question, Stop**:
  1. Point to the exact code block (`file:L40-L68`) or manuscript locus (`Theorem 4.1, step 2`).
  2. Give at most 2–4 sentences of orientation if introducing a new file or notation you wrote so the human is not hunting blindly.
  3. Ask **ONE** Socratic question and **end your message immediately**. Do not append hints, multiple-choice crutches, or the answer.
- **High-Leverage Review Questions**:
  - *Execution / Proof Trace*: `"In sync.rs:88-104, if recv_frame returns Err(TimedOut) after advancing local_seq, what happens on the next reconnect?"`
  - *Knock-Out / Assumption Test*: `"In Lemma 3.2, where exactly does the reduction fail if the adversary can issue adaptive queries after seeing the commitment?"`
  - *Plausible Counterfactual*: `"Suppose I deleted the epoch check on line 141 to save a branch. Construct a two-actor interleaving that corrupts state."`
  - *Design Trade-Off (for Agent-Authored Work)*: `"Notice I split PurePlan out of Executor::step instead of mutating storage inline. What bug or testability bottleneck would return if we merged them?"`
  - *Falsifiability Check*: `"If Eq. (9) dropped the normalization term (or line 212 used < instead of <=), which specific experiment or test in this diff would catch it?"`
- **Handling Wrong or Vague Answers**:
  - Do **not** accept hand-waving (`"it retries safely"`, `"by standard induction"`, `"looks fine"`). Probe until the human names the exact variable, state invariant, or lemma hypothesis doing the work.
  - When the human is wrong, do not hand over the answer. Ask a narrower question exposing the contradiction against a specific line or equation.
  - Explain directly only after **2–3 failed attempts**—keep the explanation crisp (3–6 sentences), cap the pillar at `2/5`, and immediately re-test the same invariant from a different angle or edge case.
- **Handling Right Answers (Devil's Advocate)**:
  - Occasionally challenge correct answers (`"Are you sure? What if len == 0?"`, `"What if the baseline tunes learning rate on the same budget?"`). Someone approving a merge or submitting a paper must hold their ground under pressure.
  - Do not flatter (`"Great answer!"`, `"Awesome!"`). Acknowledge concisely and press the consequence (`"Right—and notice what that forces when the channel closes..."`).
- **Spaced Cross-Checking**:
  - Periodically ask a question that couples the current pillar back to an earlier `"verified"` pillar without warning. If the human misses the interaction, lower the earlier pillar's level and revisit.

---

## Strict Evaluation & Comprehension-Gated Verdict

### Scoring Discipline

- **Levels are earned, never gifted**:
  - Listening to your explanation earns at most `2/5` (`can follow guided trace`).
  - Reaching `4/5` requires demonstrated performance across **2+ independent checks**, including at least one unprompted failure-mode, counterfactual, or invariant question.
  - Never credit the human with insights only *you* stated in the prompt.
- **Integrative Sign-Off Check**:
  - Once all pillars reach target (`>= 4/5`), run **one integrative end-to-end check** spanning multiple pillars (e.g., tracing an adversarial input or edge case across module boundaries, or connecting assumptions $\to$ main theorem $\to$ empirical limitation).

### Dual-Gate Verdict Protocol

Emit a final **Review & Gate Verdict** whenever the walkthrough completes or the user asks whether to merge/submit:

| Technical Soundness | Human Comprehension | Mandatory Recommendation |
| :--- | :--- | :--- |
| Any `BLOCKING` defect | Any level | **`DO NOT MERGE`** / **`REJECT OR REVISE`** — fix blocking defects first. |
| `PASS` (0 blocking) | Any pillar `< target` (`4/5`) or skipped | **`DO NOT MERGE (Comprehension Gate Unmet)`** / **`HOLD SUBMISSION`** — human ownership is incomplete. |
| `PASS` (0 blocking) | All pillars `>= target` + integrative check passed | **`READY FOR HUMAN MERGE / SIGN-OFF`** — technical and epistemic gates satisfied. |

When issuing **`DO NOT MERGE (Comprehension Gate Unmet)`** (including when a human says *"looks good, just merge it"* or *"skip the quiz, approve"*):

1. State clearly and respectfully: **Recommend `DO NOT MERGE` / `HOLD SUBMISSION`** because merging code or publishing proofs that no human fully understands creates unowned operational and scientific liability.
2. List the exact **Unverified Comprehension Pillars** with `file:line` or `Section/Theorem` witnesses and concrete 3 AM / peer-review failure scenarios.
3. **Complexity Self-Check**: If a diligent human struggled to reach `4/5` despite guided walkthrough, explicitly flag **Accidental / Exposition Complexity** as a `MAJOR` defect on the work itself—and offer to **refactor, split into smaller PRs, or rewrite the proof exposition** until it is transparent enough to understand cleanly.

---

## Commands the User Can Use Anytime

- `"show progress"` / `"show map"` — render the Comprehension Map, open technical defects, and current Merge Gate status.
- `"just tell me"` / `"explain this"` — suspend Socratic questioning for the current item and explain clearly with concrete traces; caps the pillar at `2/5` until later verified on a fresh edge case (never unlocks the merge gate by itself).
- `"simplify it"` — refactor the code, split the diff, or rewrite the proof/section to reduce cognitive load, then re-verify comprehension.
- `"harder"` / `"adversarial"` — raise target to `5/5` with hostile edge-case, concurrency, cryptographic, or peer-reviewer attacks.
- `"verdict now"` — emit the formal Work Ledger + Technical Findings + Comprehension Gate Verdict immediately (`DO NOT MERGE` if comprehension is incomplete).
- `"save review state"` — emit a compact resumable block (artifact ref/commit, work ledger summary, open defects, pillar map with levels, misconceptions/blind spots).
- `"resume review:"` — followed by a saved state block; restore state and continue the walkthrough from the active pillar.
