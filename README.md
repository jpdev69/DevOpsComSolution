# DevOpsComSolution — DevOps Intuition Simulator

An interactive, scenario-driven multiple-choice quiz that trains DevOps / Platform / SRE intuition:
spotting hidden dependencies, wrong assumptions, and production failure modes before they become incidents.

The goal is **operational reasoning, not memorization**. Every question follows the mental loop:

> What changed? → What does it depend on? → What else must change with it? →
> What if it only partially succeeds? → Can I roll it back? → How would I know it failed?

## Quick start

No build step, no dependencies — it is a single static file.

```powershell
# Option 1: open directly
Start-Process index.html

# Option 2: serve locally
python -m http.server 8080
# then visit http://localhost:8080/index.html
```

## How to play

1. Each round presents **10 scenarios**, ordered Level 1 → Level 4 within the round.
2. Choose an answer with the mouse or keys **A–D**; press **Enter** to advance.
   Options are **shuffled every time a question is shown**, so the correct answer lands uniformly
   across A–D and re-asked questions cannot be answered from position memory.
3. After each answer you immediately get:
   - The correct answer and reasoning
   - A **mental model** (the reusable principle)
   - **Why each distractor is weaker** — a specific note for every wrong option
   - The **DevOps instinct** a strong engineer would voice in that situation
4. At the end of a round, the readout reports: level (Beginner → Advanced), strengths,
   weaknesses (with `recurring` flags across rounds), **mental models to revisit**, and next-round focus.
5. The **review section** expands every missed question with its full feedback — no replay needed.
6. The next round is **adaptive**: it concentrates on the categories you missed, re-asks questions
   you got wrong, and raises difficulty once you score 8+.

Progress (stats, misses by category, score history, round) is saved in `localStorage` between
sessions; use **Reset progress** on the results page to start clean. **Copy summary** exports the
round readout as text.

## Content

- **53 scenarios** across 15 areas: Configuration, Database, Dependencies, Containers, Networking,
  CI/CD, Kubernetes, Deployment, Observability, Security, Scalability, Git/Releases, Reliability,
  Infrastructure, and Ownership — 12 of them spanning 3+ difficulty levels.
- **4 difficulty levels**: Recognition → Reasoning → Production intuition → Senior SRE reasoning.
- **159 distractor rationales** — every wrong option explains *why* it is plausible but weaker,
  so you reason about relevance rather than spotting the obviously-correct answer.
- **Deep links**: every question updates the URL to `#q=N`; opening that link starts a focused
  one-question practice round for sharing or revisiting a specific scenario.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The entire app: styles, markup, question bank, adaptive engine (single-file by design). |
| `DEVELOPMENT.md` | Development plan, phase-by-phase record of improvements, architecture, and roadmap. |

## Question schema

Questions live in the `questionBank` array inside `index.html`. To add one:

```js
{ category:'Database', level:2,
  question:'The scenario-driven question?',
  scenario:'One or two sentences of context or symptoms.',
  options:['Plausible A','Plausible B','Plausible C','Plausible D'],
  answer:2,                                   // 0-based index of the correct option
  why:'Why the correct answer is most directly tied to the failure.',
  model:'The short reusable principle to remember.',
  instinct:'The question a strong DevOps engineer would ask out loud.',
  notes:['Why A is weaker','Why B is weaker','','Why D is weaker'] } // '' at the answer index
```

## Verification

The embedded script is checked after changes with:

```powershell
# syntax check of the embedded <script>
# (extract with PowerShell, then)
node --check quiz-extract.js

# functional check: DOM-stubbed autoplay of 8 full rounds
node quiz-sim.js quiz-extract.js
```

The simulation asserts: 50+ question bank with 3+ level coverage in 12 categories; 10 unique
questions per round; progressive levels; a distractor note for every wrong option; weakness-weighted
adaptive rounds; deep-link parsing and fallback; persistence write/restore/reset; review-mode output
— over 8 autoplayed rounds with no crashes.

## Roadmap

See `DEVELOPMENT.md` for the detailed plan and full phase history.
