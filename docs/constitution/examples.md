# Clean-Room Examples (`Kit`)

Short, sanitized examples illustrating how `Kit` behaves in practice.

## 1. Strictly One Question Per `Q#` (Good vs. Avoid)

**Avoid (bundled):**
> ### Q4. Hosting & Auth
> 1. Do you want VPS or Kubernetes? 2. Should admins log in with email or phone?
> **Answer:**

**Good (one decision, full `?`, 1-line stake, one option per line with pros/cons, one `Answer:`):**
> ### Q4. Where should the web app run once it works on your computer?
> - **Why it matters:** Chooses whether we prepare simple Docker files for a single server or Kubernetes manifests.
> - **Options:**
>   - **A (Recommended):** Run on a single server first — *Pro:* fastest setup and lower cost. *Con:* manual scaling later.
>   - **B:** Deploy to an existing Kubernetes cluster — *Pro:* zero extra server management. *Con:* requires cluster access and pack setup.
>   - **C:** Keep local only for now — *Pro:* zero deployment risk. *Con:* no external access yet.
> - **Answer:**

## 2. Beginner-First vs. Experienced Framing (`03-roadmap`)

- **Beginner view (default):** *"Should we build a fast working draft first and adjust it together, or map out the screens and data carefully before writing code?"*
- **Experienced view (only when marked comfortable):** Includes a concise folded *"Internal details"* note mentioning selected capability files and step paths so power users can customize freely.

## 3. End-of-Step 3-Option Handoff (Zero Open Questions)

> `02-idea` is complete — I saved the project summary in `docs/living/sources.md`.
>
> What would you like to do next?
> 1. Read `docs/living/sources.md` and leave any `COMMENT:` notes (reply `I commented`).
> 2. Move to **`03-roadmap`** *(say `ok` / `باشه`, press `Tab` if your tool suggests it, or open a fresh chat and run `/step 03-roadmap`)*.
> 3. Do something else *(tell me in chat)*.

## 4. Multi-Component App Composition (`Desktop + API + Web Admin`)

When a goal spans multiple surfaces, `03-roadmap` asks about layout before creating build steps — never assuming one folder fits all:
- Option A: Monorepo `deliverables/app/` with `apps/desktop`, `apps/api`, `apps/admin`.
- Option B: Separate folders `deliverables/desktop/`, `deliverables/api/`, `deliverables/admin/`.
- Visual preview gate (`design`) applies to **every** chosen user-facing surface: *"No app implementation code is written until you inspect and approve interactive HTML/CSS/SVG/image previews."*

## 5. `discover` Verdict Example (Kill/Park Is a Success)

- **Idea:** Offline team note-sync mobile app.
- **Evidence against (`cited` vs. `ASSUMPTION`):** 4 mature open-source alternatives already solve offline markdown sync (`cited`); zero interviews yet proving teammates want a custom app (`ASSUMPTION`).
- **Verdict:** `park-or-kill` — test an existing tool for 2 weeks before spending build effort. *(Recorded cleanly in `docs/living/roadmap.md`.)*

## 6. Minor Bug-Fix Guardrail Example (`/new-version`)

- **Analysis (`01-analysis-login-crash.md`):** Merit verdict = `valid`; root cause = `Product defect` (empty password dereference in `auth/login.ts`); planned files = `auth/login.ts`, `auth/login.test.ts`.
- **Fix (`02-build-journal-login-crash.md`):** If root cause turns out to live in `api/validate.ts` instead, **stop editing**, log under **Deviations from Assessment**, and re-triage.
- **Read-only verify:** `unit tests` = `passed`; `actual empty-password form submit` = `not-run` (no browser available) → honest verdict = **`partial`** (never claim `verified` until the symptom itself is exercised!).

## 7. Persian (RTL) Analysis Round & Deliverables Keys

When `Document language` is **Persian**, every mixed line starts with a Persian word (using `به واقع` *only* when no natural Persian opener fits), **all** headings/keys/options/labels are Persian (with `(English)` when helpful; acronyms like `MCP` and `API` exempt), options sit one per line (`الف`/`ب`/`ج` + pros/cons), and `IN` / `OUT` occupy two separate lines:

> ### سؤال ۱. چطور `MCP`‌های شخصی در نسخه اول تعریف شوند؟
> - **چرا مهم است:** مرز امنیتی تنظیمات محلی کاربر و حجم کار نسخه اول را مشخص می‌کند.
> - **گزینه‌ها:**
>   - **الف (پیشنهادی):** فقط تعریف دستی در صفحه تنظیمات پیشرفته — *مزیت:* ایمنی بیشتر در برابر تزریق دستور. *محدودیت:* راحتی کمتر نسبت به ویرایش گفت‌وگویی.
>   - **ب:** پیشنهاد تغییر از طریق گفت‌وگو با کارت تأیید واضح — *مزیت:* تجربه کاربری سریع‌تر. *محدودیت:* نیاز به طراحی و آزمون کارت تأیید.
> - **پاسخ شما:**

Sample mixed bullet genuinely starting with an acronym (showing `به واقع` fallback):

> - به واقع `API` درگاه مرکزی کلیدهای تأمین‌کننده را فقط سمت سرور نگه می‌دارد.

Sample Persian `deliverables.md` entry keys (separate IN and OUT lines):

> - **مسیر و قالب دقیق (Path & Exact Format):** `deliverables/api/` (سرویس قابل کانتینرسازی)
> - **آنچه صراحتاً باید باشد (محدوده داخلی):** درگاه اصلی، دفترکل اتمیک، بررسی سلامت سرویس
> - **آنچه صراحتاً نباید باشد (خارج از محدوده):** نگهداری کلید محرمانه در کلاینت، پنل پیامک واقعی
