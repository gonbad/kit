# Audited Security & Developer Skills Catalog (`repo-catalog.md`)

Every entry below was cloned into an isolated `/tmp/` staging directory on `2026-12-22` and scanned with **3 deterministic static layers** (offline pure-Python checks, Cisco `skill-scanner 2.3.4 --use-behavioral`, and NVIDIA `skillspector 2.14.0 --no-llm`; LLM-judge **OFF** throughout).

- **`install-allowed`:** Passed Cisco + NVIDIA cleanly with exact 40-char pinned `commit_sha`. Still requires explicit user `"yes"` before installing.
- **`discovery-only` (fail-closed default):** Flagged findings (often defensive attack examples, remote pipe-to-shell installer docs, or scanner timeout). **Do NOT install automatically** — human manual review required before any override.

## Pre-Audited Skill Entries

| Skill | Repo URL (HTTPS-Only) | Subpath | `install_policy` | Pinned `commit_sha` (40-char) | Audited Date | Scanner Verdict (`python-static` / `cisco` / `skillspector`) | Purpose & Notes |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **`semgrep`** | `https://github.com/semgrep/skills` | `skills/semgrep` | **`install-allowed`** | `68177b8830f96cd9d10dacbb14dde2566360503d` | `2026-12-22` | `clean` / `ok` / `ok` | Static analysis (SQLi, XSS, command injection, SSRF) with Semgrep CLI. |
| **`differential-review`** | `https://github.com/trailofbits/skills` | `plugins/differential-review/skills/differential-review` | **`install-allowed`** | `c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5` | `2026-12-22` | `clean` / `ok` / `ok` | Security-focused diff and pull-request review (Trail of Bits). |
| **`frontend-design`** | `https://github.com/anthropics/skills` | `skills/frontend-design` | **`install-allowed`** | `c82f95bc9d46711013adb11f692bcd915f559ce0` | `2026-12-22` | `1 medium (Apache LICENSE http://)` / `ok` / `ok` | Official frontend visual design guidance (Anthropic). Only `python-static` hit is the standard Apache-2.0 LICENSE URL (non-executable prose); Cisco and NVIDIA returned `ok`. |
| **`code-security`** | `https://github.com/semgrep/skills` | `skills/code-security` | `discovery-only` | `68177b8830f96cd9d10dacbb14dde2566360503d` | `2026-12-22` | `findings` (`http://`, `eval`/`exec` examples) / `HIGH` (`MDBLOCK_PYTHON_EVAL_EXEC`) / `CRITICAL` (score 100) | Proactive SQLi/XSS/SSRF rules — static scanners likely fired on defensive attack-example snippets; requires human review before any install. |
| **`llm-security`** | `https://github.com/semgrep/skills` | `skills/llm-security` | `discovery-only` | `68177b8830f96cd9d10dacbb14dde2566360503d` | `2026-12-22` | `clean` / `ok` / `CRITICAL` (score 100: YARA, Anti-Refusal, Prompt Injection) | LLM security checklist — scanner flagged embedded attack-pattern phrases; manual review required before install. |
| **`security-audit`** | `https://github.com/cloudflare/security-audit-skill` | `skills/security-audit` | `discovery-only` | `ff8913ca900023b4b50b7d0db54fb9c321d7d29f` | `2026-12-22` | `high` (HTML comment keywords) / `MEDIUM` (JS network primitives) / `INCOMPLETE SCAN` (180s timeout) | Multi-phase security audit harness — incomplete static scan; do not auto-install. |
| **`webapp-testing`** | `https://github.com/anthropics/skills` | `skills/webapp-testing` | `discovery-only` | `c82f95bc9d46711013adb11f692bcd915f559ce0` | `2026-12-22` | `2 medium (Apache LICENSE http://)` / `HIGH` (`shell=True`) / `ok` | Playwright webapp testing helper — manual review of `shell=True` usage required. |
| **`modern-python`** | `https://github.com/trailofbits/skills` | `plugins/modern-python/skills/modern-python` | `discovery-only` | `c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5` | `2026-12-22` | `critical` (pipe-to-shell docs) / `HIGH` (`PIPELINE_TAINT_FLOW`) / `CRITICAL` (score 82) | Modern Python tooling docs — flagged remote pipe-to-shell installer snippets; manual review required. |

## Safe Protocol for Requesting Any Unlisted Skill

1. **Warn once:** Third-party skills run instructions inside your AI agent context alongside file and shell access (OWASP LLM01 / AST10 risk).
2. **Never let the AI read raw untrusted bytes first:** Fetch over **HTTPS-only** (no downgrade redirects; zero `file:`/`ftp:`/private IPs/metadata hosts) into an isolated staging folder outside the project (rejecting symlinks and path escapes).
3. **Run deterministic static scanners with LLM analysis OFF:** For example `skill-scanner scan <dir> --use-behavioral --fail-on-findings` and `skillspector scan <dir> --no-llm` (if **either** scanner binary is missing, times out, or crashes, mark the report **`INCOMPLETE SCAN`** honestly naming the skipped/failed tool — never claim `"clean"`).
4. **Explicit human `"yes"` gate:** Show the honest scan summary and pinned 40-char commit SHA; install and log in `docs/living/config.md` only after explicit owner confirmation.

## Core Threat Defense Checklist (Built-In Even Without Installing Any Skill)

When writing web, API, or agent apps, cover these baseline defenses automatically inside specs and verification:
- **SQL Injection (SQLi):** Parameterized queries / ORM bindings everywhere — zero string concatenation.
- **Cross-Site Scripting (XSS):** Context-aware output encoding, framework escaping, strict sanitizer (e.g., DOMPurify) for rich HTML, CSP headers.
- **Command Injection & Path Traversal:** Argument arrays (no `shell=True`), canonicalized paths checked inside allowed root, symlink rejection.
- **SSRF:** Enforce HTTPS-only, block loopback / RFC1918 / cloud metadata endpoints, disallow downgrade redirects.
- **Auth & Secrets:** Per-user authz checks on every endpoint, rate limiting / anti-brute-force, secrets strictly outside client bundles and Git.
