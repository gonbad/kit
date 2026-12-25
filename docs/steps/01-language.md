# Step `01-language`: Languages & Local Setup

> **Plain-language goal:** Choose what language we speak in chat, what language notes are written in, detect what tools are on this computer, and set up safe local version history — with zero remote Git nagging.

## Inline Shortcuts (Optional)

Accepts optional case-insensitive inline arguments via `/step 01 ...`:
- Two positional tokens: chat language then document language (e.g., `/step 01 en en`, `/step 01 fa fa`, `/step 01 en fa`).
- Labeled tokens: `chat:<lang>`, `docs:<lang>`.
- Aliases: `en`/`english`/`انگلیسی` → `English`, `fa`/`persian`/`فارسی` → `Persian`.
- If an argument is unrecognized or missing, note it briefly and fall back to the bilingual picker below.

## Procedure

1. **Resume check:** If `docs/living/profile.md` already has both languages saved and local Git configured, show the saved summary and ask what to update (or offer 1 direct action to move straight to `02-idea`).
2. **Choose Conversation language** (**call the host's native multi-choice picker whenever available** — `ask_question` on Antigravity, `AskUserQuestion` on Claude Code, `request_user_input` on Codex; fall back to plain text *only* if unavailable):
   > Which language would you like to use in chat? **English (recommended)** or **Persian**?
   >
   > زبان گفت‌وگو را چه انتخاب می‌کنید؟ **انگلیسی (پیشنهادی)** یا **فارسی**؟
   Save immediately in `docs/living/profile.md` and use it from the very next reply onward.
3. **Choose Document language** (also using the host's native multi-choice picker whenever available — `ask_question`, `AskUserQuestion`, or `request_user_input`; independent of chat language and product audience language; technical API/CLI procedures stay in English). Recommend English if comfortable, Persian otherwise. Save immediately in `docs/living/profile.md`.
4. **Auto-detect computer & AI host capabilities** (silently, no quiz):
   - OS, shell, CPU architecture, RAM, virtualization, disk space, key installed tools, network/mirrors/proxies (silently probe reachability for `github.com`, `pypi.org`, `registry.npmjs.org`, and `registry-1.docker.io` when online; never print proxy passwords or secrets), and active AI host tools (web search, image gen, subagents, native multi-choice picker, next-step `Tab` suggestions).
   - Derive `Project name` from the workspace folder (ask only if ambiguous).
5. **Ensure local Git silently (zero remote prompt!):**
   - Run `git --version`. If missing, attempt install via detected OS package manager when non-interactive permissions permit; if elevated privileges or a password are required, print the exact one-line command and let the user run it or decline. Continue without Git **only** if install fails or is declined, recording `Git readiness: unavailable (reason)` honestly in `docs/living/profile.md`.
   - When `git` is available: if extracted without `.git`, initialize `main` with pristine template files first, then create and check out branch **`v1.0`** before saving user values in `profile.md` (so `main` stays pristine). Reuse effective `user.name`/`user.email` without asking (write missing identity locally only). Check ancestor Git roots. Verify `.gitignore` covers `**/secrets/`, `.env*`, `kubeconfig*`, `packs/`, `/build/`, `/existing/*` (keeping `existing/README.md` tracked), and `/modules/product-discovery/books/*` (keeping `modules/product-discovery/books/README.md` tracked).
   - Do **not** prompt for a remote backup URL here — `03-roadmap` asks once at the end of planning.
6. **Prepare `02-idea` input:** Create a short deletable `docs/versions/vX/vX.0/02-idea/00-idea-input.md` written in `Document language` (with zero jargon, inviting the user to describe their idea freely or list prior folders).
7. **Sync & Hand Off:**
   - Update `docs/living/config.md` (`01-language` → `✅`, `02-idea` → `🔵`) and `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v1.0`, `Active branch: v1.0` or `none`, `Active step: 02-idea`, `Current focus: 02-idea`, `Active input: docs/versions/v1/v1.0/02-idea/00-idea-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: /step 02-idea`).
   - Commit (`Source: assistant`, when Git is available).
   - Offer **1 direct next action** (do **not** ask the user to comment on `profile.md`): point to the newly created `docs/versions/v1/v1.0/02-idea/00-idea-input.md` (and `existing/`), invite them to write/paste their idea (or reply `ok` / `باشه` / run `/step 02-idea`), and mention passively that languages can be changed anytime via `/step 01-language`. Show Progress Rail and 2-command footer.
