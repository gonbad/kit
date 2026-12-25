---
id: pacing
name: "Project Pace (fast / careful / custom)"
category: pacing
default: false
summary: "Fast working draft (fast) vs. careful spec-first (careful) vs. custom pacing + docs/handoff.md graduation schema."
requires: []
conflicts: []
steps: ["triage", "build", "graduate", "glossary", "deliverables", "specs", "consistency-check"]
---

# Project Pace (`fast` / `careful` / `custom`)

Sets how much upfront planning runs before building, without disabling any of the **3 Safety Guardrails** (secret hygiene, untrusted-input/URL/skill isolation, irreversibility confirmation).

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** On almost every `03-roadmap` run in plain language (*"fast working draft first vs. careful plan first?"*).
- **Switch anytime:** Users can re-run `/step 03-roadmap` mid-project without losing prior work or history.

## 2. `03-roadmap` Settings *(plain language to beginners)*

- **Pace:** `fast` (lean step files, working draft quickly) · `careful` (separate focused specs before coding) · `custom`.
- **Include `graduate` step (when `fast`):** `yes` / `no` *(default `yes` if prototype may later become a larger project or reusable kit)*.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`fast`:** lean `triage`, `build` *(re-runnable)*, optional `graduate` — adapted from [steps-fast.md](steps-fast.md) and [handoff-schema.md](handoff-schema.md). *(Zero boilerplate!)*
- **`careful`:** `glossary`, `deliverables`, `specs` (draft-first, with strictly internal `Clear/Partial/Missing` gap check — never printed as a table — no question cap, `?` + *Why it matters*), optional read-only `consistency-check`, `build` — adapted from [steps-careful.md](steps-careful.md).

## 4. Living Docs & Paths Created

- `docs/living/config.md` (`Pace: fast | careful | custom`).
- `docs/living/product/` *(when specs run)*.
- `docs/handoff.md` *(when `graduate` runs)*.

## 5. Companion Guides

- [steps-fast.md](steps-fast.md) — 2-lane triage, fast iteration, Build Journal discipline.
- [steps-careful.md](steps-careful.md) — Staged spec-first workflow, pre-build consistency check, two-pass audit.
- [handoff-schema.md](handoff-schema.md) — Secret-free `docs/handoff.md` graduation template.

## 6. Composition Hooks, Risks & Workarounds

- When paired with `web-app`, `web-app`'s focused spec steps replace generic `specs`.
- When paired with `design`, insert visual preview step *strictly before* any app build step.
- *Trade-off risk:* `fast` on a multi-component system can leave hidden assumptions unwritten; *workaround:* re-run `/step 03-roadmap` later to add focused specs.
