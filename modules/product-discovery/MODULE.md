---
id: product-discovery
name: "Product Discovery & Reality Check"
category: mentorship
default: false
summary: "Single optional discover step (Evidence Against, ASSUMPTION vs cited-fact, go/needs-more-info/park-or-kill) + RAT/OST/Cold Start/Hooked + private books/ slot."
requires: []
conflicts: []
steps: ["discover", "mentor-review"]
---

# Product Discovery & Reality Check

Lightweight, honest reality-check before building an unproven idea — **for any product, tool, or startup** — without drowning simple non-startup ideas in startup jargon.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Whenever the user is unsure whether an idea is worth building yet, OR building a new customer-facing product, marketplace, or retention redesign.
- **Do NOT force:** Skip cleanly when the user already has a commissioned/validated spec or internal utility.

## 2. `03-roadmap` Questions & Settings *(asked once accepted; plain language)*

- **Depth:** `quick reality check` *(default: Evidence Against + facts vs. assumptions + verdict)* vs. `full customer product discovery` *(adds RAT/OST, Cold Start if marketplace, Hooked if existing-product retention)* vs. **your own research framework/checklist**.
- **Private reference books supplied?** Check `modules/product-discovery/books/` *(optional user-supplied `.pdf`/`.epub`/`.md`/`.txt`, git-ignored and never required)*.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`discover`** *(single lightweight step)*:
  1. **Evidence Against & Existing Alternatives:** Actively look for reasons *not* to build this (mature open-source/commercial alternatives, real user friction, cost of maintenance). Apply the **URL Trust Policy** if researching external pages!
  2. **Fact vs. Assumption tagging:** Tag every claim **`cited`** (verified source/observation) vs. **`ASSUMPTION`** (unproven belief).
  3. **Optional product frameworks** *(only when `full customer product discovery` is selected — see [frameworks.md](frameworks.md))*.
  4. **Explicit verdict:** **`go`** · **`needs-more-info`** *(name the missing facts)* · **`park-or-kill`** *(explicitly celebrate killing or parking a weak idea with a documented reason as a successful outcome!)*.
- **`mentor-review`** *(optional post-slice checkpoint for customer products)*: Evaluate real usage evidence and next smallest learning experiment.

## 4. Living Docs & Project Paths Created

- `docs/living/discovery.md` (Evidence Against, tagged assumptions, verdict, optional RAT/OST notes; parked/killed ideas logged in `docs/living/roadmap.md`).
- Private optional files inside `modules/product-discovery/books/` (git-ignored; read targeted chapters only).

## 5. Companion Guides

- [frameworks.md](frameworks.md) — Actionable worksheets (RAT, OST, Cold Start, Hooked).
- [books/README.md](books/README.md) — Private slot rules.

## 6. Composition Hooks, Risks & Workarounds

- Runs **before** `deliverables` / `web-prd` / `build`.
- *Premature-build risk:* Spending weeks building before checking alternatives or testing the riskiest belief; *workaround:* run one crisp `discover` round and treat `park-or-kill` as a win.
