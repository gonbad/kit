# User Preferences (`docs/living/preferences.md`)

Always read at session entry. Non-conflicting project lessons discovered during analysis rounds are applied right here immediately (keeping `CLAUDE.md`/`AGENTS.md`/`GEMINI.md` immutable unless the user explicitly asks to edit them). Mark single observations `[observed once]` until confirmed or repeated, then promote to `[confirmed]`.

## Always Read & Current Structure

- **Always read:**
  - `docs/living/preferences.md` *(this file)*
  - `docs/living/status.md`
  - `docs/living/profile.md`
  - `docs/living/config.md`
  - `docs/living/sources.md`
  - `docs/living/glossary.md`
  - `docs/living/deliverables.md`
  - `docs/living/roadmap.md`
  - `docs/living/method/references.md`
- **Current `docs/living/` structure:**
  - All 9 files listed above, plus optional specs created later under `docs/living/product/`.

## Languages

- **Conversation language:** unset *(configured in `01-language`; change anytime via chat or `/step 01-language`)*
- **Document language:** unset *(configured in `01-language`; change anytime via chat or `/step 01-language`)*
- **Product audience language:** unset
- **Technical procedures (API/CLI/commands/paths/verbatim quotes):** English

*(Mirror updates in `docs/living/profile.md` whenever changing languages.)*

## Advisor Style

- **Fearless, caring critical advisor:** ON *(default — adjust or turn off anytime)*
  - Spot omissions (*"you missed X"*), warn against reinventing solved problems (*"standard solution Y already exists"*), point out edge cases, unclear concepts, and prerequisites worth learning first.
  - Speak plainly and gently. Always leave the final decision to the user — once decided, stop pushing and execute cleanly.

## Optional Build Verification

- **Optional editable default (non-trivial builds):** Run a read-only **Fresh-Eyes Clean-Room Semantic Audit** (`deliverables/<target>/` + its `docs/living/deliverables.md` brief only) — and, on `careful` pace, a separate read-only **Requirements Convergence Check** (live specs vs. built output, max 2 auto-passes) — before finalizing. Remove or adjust this line anytime if you prefer lighter checks.

## Persian Markdown & RTL Rules *(applies when `Document language` is Persian)*

- **Line-start rule:** Every mixed Persian–English prose line, bullet, heading, or table-label cell starts with a Persian word. Prefer a natural Persian opener; prepend **`به واقع`** at line start *only* when a mixed line genuinely begins with a Latin token or acronym and no natural Persian opener fits.
  - *Bad:* `docker compose up را اجرا کنید.`
  - *Good:* دستور `docker compose up` را اجرا کنید. (or: به واقع `API` در نسخه ۱ آماده است.)
- **Mid-line rule:** Keep a **single coherent multi-word Latin phrase** intact (zero Persian connectors inserted inside it — e.g., `harry potter and the goblet of fire`). Whenever **two distinct adjacent non-Persian phrases, identifiers, acronyms, or numbers** sit side by side, insert a short natural Persian connector (`و`، `یا`، `با`، `در`، `از`، `نسخه`، `برای`, or `به واقع` only when no smoother Persian word fits).
  - *Single phrase (intact):* در رمان `harry potter and the goblet of fire` این الگو دیده می‌شود.
  - *Two distinct tokens (connector inserted):* برای مقایسه نسخه 1.0 و نسخه 2.0 از واسط `API` جدید استفاده کنید.
- **Universal Persian labels & keys:** Write all headings, field keys (including `deliverables.md`), table headers, status tags, and option labels in Persian — adding `(English equivalent)` when helpful (well-known acronyms like `MCP`, `API`, `URL`, `CLI`, `RTL`, `HTML`, `CSS`, `SVG`, `SQL`, `JWT`, `TLS`, `RBAC`, `JSON`, `YAML`, `SSH`, `GPU`, `OTP`, `UI`, `UX` exempt). Use **`سؤال ۱.`** (never `Q1.`), **`چرا مهم است:`**, **`**پاسخ شما:**`**, options one per line with **`الف`، `ب`، `ج`، `د`...** (+ `مزیت`/`محدودیت`), separate **`آنچه صراحتاً باید باشد (در محدوده پروژه):`** / **`آنچه صراحتاً نباید باشد (خارج از محدوده):`**, and plain status words **`نهایی‌شده`/`تأییدشده`** and **`منتظر پاسخ شما`** (never `قفل`/`باز`).

## Standing Preferences & Learned Lessons

- *(Lessons extracted from analysis rounds are recorded here automatically.)*

## Informed Overrides, Pre-Authorizations & Anti-Patterns

- *(none yet)*
