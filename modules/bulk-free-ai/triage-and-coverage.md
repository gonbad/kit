# Three-Layer Triage & Deterministic Coverage Audit

Funnel large raw outputs into a compact, trustworthy checklist without forcing a human to read hundreds of pages.

## 1. Three-Layer Triage Funnel

1. **Layer 1 — Free/Bulk AI JSON Scoring:** Require each worker output to emit compact structured JSON alongside prose, including a **numeric confidence score (`0..100`)**, concise rationale, evidence paths/lines, and category label. Never impose an artificial quota (such as *"flag at least 5 items"*) — honest zero-issue results must stay allowed.
2. **Layer 2 — Deterministic Merge & Strong-AI Review:** Programmatically merge, deduplicate, and schema-validate all Layer-1 JSON files. Route borderline/high-impact items plus a **stratified random sample** of low-risk passes to a stronger model to measure real precision/recall and spot blind spots.
3. **Layer 3 — Targeted Human Accept/Reject:** Present only the distilled high-signal queue for human decision (`accept` / `reject` / `defer`), paired with a **human-language labels guide** whose allowed label IDs are programmatically parity-checked against the JSON schema so terminology never drifts.

## 2. Deterministic Coverage & Hygiene Script Checks

Generate a fast zero-LLM verification script (`check_coverage.py` or equivalent inside your project) asserting:
- **100% completion:** Every input unit in the manifest maps to an expected output (zero silently dropped items or truncated JSON).
- **Schema validity:** Valid UTF-8, required fields present, confidence values strictly integers in `0..100`, valid label IDs matching the labels guide.
- **Secret scan:** Zero tokens, passwords, private keys, or proxy credentials leaked into generated reports.
- **Optional RTL line-start check (when Document/Audience language is Persian):** Flag mixed-direction prose lines that start with a Latin character or command instead of a Persian word.
