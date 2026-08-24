# Development Plan

Project: **DevOpsComSolution — DevOps Intuition Simulator**
Implementation: `index.html` (single-file static app: CSS + markup + JS, no build step, no dependencies)

This document records the development plan, what has been accomplished in each phase,
the architecture decisions behind the current build, how the build is verified, and what comes next.

---

## 1. Objectives (from the spec)

- Train **operational reasoning** (hidden assumptions, dependencies, failure modes), not definitions.
- 10-question rounds of 4-option scenarios across 13+ DevOps areas and 4 difficulty levels.
- After every answer: correct answer, why, mental model, **why each distractor is weaker**, DevOps instinct.
- After every round: strengths, repeated misunderstandings, missed assumptions, next focus, approximate level.
- **Adaptive behavior**: later rounds target weaknesses and increase difficulty as the player improves.
- Prefer automation/guardrail questions; plausible (not silly) distractors; pattern repetition over trivia.

## 2. Baseline audit (Phase 0) — starting state and gaps found

The inherited `index.html` already had: 29 questions with `why`/`model`/`instinct`, level tags,
a 10-question round, a results readout, A–D keyboard selection, and a basic adaptive pass.

Gap analysis against the spec:

| # | Finding | Severity |
| --- | --- | --- |
| 1 | **Adaptive engine exhausted the bank and crashed.** It only excluded the previous round, so after ~3 rounds `unseen` was empty → `roundQuestions` empty → `render()` on `undefined`. | Critical |
| 2 | **"Why the other answers are wrong" was fake** — it re-listed distractor text with no explanation, violating the spec. | High |
| 3 | Rounds were static slices of the bank: no difficulty progression, missed questions never revisited, weaknesses only skimmed. | High |
| 4 | Results readout missed spec items: no "assumptions/mental models you failed to notice", no recurring-mistake tracking across rounds, no score history. | Medium |
| 5 | Minor UX: no keyboard advance; round state not fully reset between rounds. | Low |

## 3. Plan and accomplishments

### Phase 1 — Correctness fixes ✅ Complete

- [x] Replaced the exhaustion-prone selection with a bank-wide **ranked selection engine** (`buildRound()`)
      that works indefinitely (verified through 8 simulated rounds).
- [x] Removed all `previousRound` state; full reset of `selected`/`answers`/`score` between rounds.

### Phase 2 — Content depth ✅ Complete

- [x] Authored **87 distractor rationales** (29 questions × 3 wrong options) as a `notes[]` field
      aligned to the `options[]` index; `''` marks the correct option.
- [x] Feedback now renders each distractor with its specific reason, one per line.

### Phase 3 — Adaptive engine ✅ Complete

Per-question history is tracked in `stats` (`{seen, wrong}`). Each round ranks the whole bank:

```
rank = random() * 12                      # variety, prevents identical rounds
     + 100  if never seen                 # cover the bank first
     + 60   if previously answered wrong  # re-ask what you missed
     + 20   if seen and correct           # spaced review filler
     + 45   if its category was missed last round   # weakness focus
     + 6 * (5 - level)  while lastScore < 8  (or round 1)   # build up gradually
     + 6 * level        once lastScore >= 8                 # shift to L3–L4
```

Top 10 by rank are selected, then **sorted Level 1 → 4** for progressive difficulty within the round.

### Phase 4 — Results readout & UX ✅ Complete

- [x] **Mental models to revisit** — lists the principle (`model`) behind every missed question
      (spec: "which assumptions I failed to notice").
- [x] **Recurring-mistake tracking** — `lifetimeMisses` per category across rounds; weakness tags
      gain a `recurring` marker when a category is missed in more than one round.
- [x] **Score history** — the score line shows `round NN` and `history 10 → 7 → …`.
- [x] **Level mapping** unchanged: 0–3 Beginner, 4–5 Developing, 6–7 Intermediate, 8–9 Strong, 10 Advanced.
- [x] **Keyboard flow** — `Enter` advances; `A–D` selects (existing behavior preserved).

### Phase 5 — Verification ✅ Complete

No test framework exists in this repo, so verification is done with throwaway Node harnesses
(kept outside the project, in the temp dir):

- [x] `node --check` on the extracted `<script>` — syntax valid.
- [x] **DOM-stubbed simulation** autoplaying 8 rounds with mixed correct/incorrect answers, asserting:
  - every round has exactly 10 unique questions (rounds 4–8 previously crashed) ✅
  - levels are non-decreasing within a round ✅
  - every question has 4 options and 3 non-empty distractor notes ✅
  - after imperfect rounds, the next round over-samples missed categories (measured 34/40) ✅
  - all 29 bank questions are seen over time; score history and stats accumulate ✅

## 4. Architecture decisions

- **Single-file app.** No tooling to install; the whole simulator is offline-capable apart from
  Google Fonts. Acceptable duplication of structure keeps the question bank easy to edit by hand.
- **Question bank as data, engine as functions.** `questionBank` (declarative) is separate from
  `render / choose / showResults / buildRound` (behavior). New questions require no engine changes.
- **Rank-based adaptation** chosen over rule pipelines: one tunable formula expresses
  coverage, remediation, weakness-focus, and difficulty without special cases, and it degrades
  gracefully when the bank is small.
- **Random jitter (±12)** keeps top ranks stable in intent while avoiding perfectly repeatable rounds.
- **Options are shuffled at render time** (`optionOrders`, Fisher–Yates): the correct answer lands
  uniformly on A–D regardless of authoring order (51 of 53 bank entries author the correct option at
  index 0). `answers[]` stores displayed indices; `isMiss()`/`correctIndexOf()` translate back to the
  canonical option, so stats, persistence, adaptation, review mode, and exports stay correct.
- **State model (current session):**

  | State | Meaning |
  | --- | --- |
  | `questionBank` | Immutable content (53 items, schema in `README.md`). |
  | `optionOrders` | Per-round displayed-option permutations (Fisher–Yates shuffle) for bias-free A–D placement. |
  | `roundQuestions` / `index` / `answers` / `selected` / `score` | Current round. |
  | `stats` | Per-question `{seen, wrong}` across the session (persisted, keyed by question text). |
  | `lifetimeMisses` | Per-category miss totals across rounds → `recurring` flags (persisted). |
  | `scoreHistory` / `lastScore` / `roundNumber` | Progression and difficulty switching (persisted). |
  | `STORAGE_KEY` (`signal-noise-progress-v1`) | `localStorage` envelope holding all persisted progress. |

### Phase 6 — Content expansion ✅ Complete
- [x] Grew the bank from 29 to **53 questions** (+24 authored to spec style).
- [x] Filled category × level gaps: Database gained L2–4, Deployment L1/L3/L4, Git L1/L4,
      Dependencies L2/L3, Configuration L3/L4, Containers L2/L4, Kubernetes L1/L3, CI/CD L1/L4,
      Security L1/L4, Observability L1, Reliability L1–3. 12 of 15 categories now span 3+ levels.
- [x] Added more incident-style scenarios (CrashLoopBackOff triage, canary blind spots,
      blue/green shared-state failure, retry duplicates, noisy-neighbor degradation).
- [x] Every new question ships with 3 distractor rationales (bank total: **159 notes**).

### Phase 7 — Persistence ✅ Complete
- [x] `saveProgress()` / `loadProgress()` / `resetProgress()` wrap `localStorage`
      (key `signal-noise-progress-v1`) in try/catch so `file://` and private modes degrade safely.
- [x] Persists `roundNumber`, `lastScore`, `scoreHistory`, `lifetimeMisses`, and per-question
      `stats` (keyed by question text, so bank reordering/additions do not corrupt history).
- [x] Saved on every answer, every round end, and every round start; **Reset progress** button
      (with confirm) clears storage and in-memory state.

### Phase 8 — Review mode ✅ Complete
- [x] Results page now renders every missed question as an expandable `<details>` card:
      your answer marked, correct answer highlighted, and the full feedback block
      (why / mental model / distractor rationales / instinct) — no replay needed.

### Phase 9 — Polish ✅ Complete
- [x] **Deep links**: each render sets `#q=<bankIndex>` via `replaceState`; opening such a link
      runs a focused one-question practice round; invalid/out-of-range hashes fall back to a
      normal adaptive round. Results copy adjusts ("practice link" instead of a level verdict).
- [x] **Copy summary**: exports round score, level, history, missed categories, and mental models
      as text via `navigator.clipboard` with a textarea/`execCommand` fallback.
- [x] New CSS: `.actions-row`, `.ghost` buttons, `.review-item`/`.opt-line` review styling.

### Verification rerun after Phases 6–9 ✅
- [x] `node --check` clean; simulation harness extended to assert: bank ≥ 50, per-category level
      coverage, deep-link parse + fallbacks, persistence write each round and full restore after
      a simulated reload, reset clearing, and review-mode markup for misses and clean rounds.
- [x] One real bug found and fixed by the harness: round counter was not persisted when a new
      round started (reload resumed one round behind) — `startAdaptiveRound()` now saves.


