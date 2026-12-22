# Sanitized Multi-Instance Domain Archetypes

Four illustrative examples showing how the Two-Boundary Step Rule shapes custom `Instance Kit` commands (plus a note confirming this pattern extends beyond conversion tasks).

## 1. Forked Software Client Upgrade
- **Unit of work:** One upstream release sync onto a custom fork.
- **Commands:** `/intake-diff` (code + `bulk-free-ai` summary) → `/triage-risks` *(human gate)* → `/apply-port` (strong AI + tests) → `/qa-smoke` *(human gate)* → `/wrap`.
- **Bundled `assets/`:** Compatibility rules, behavioral test specs, coverage/diff helper scripts.

## 2. Song / Voice Audio Conversion
- **Unit of work:** One song or recording transformed with a trained voice model.
- **Commands:** `/prep-stems` (`external-gpu` / Colab) → `/listen-stems` *(human ear gate)* → `/convert-voice` (`external-gpu`) → `/mix-master` (`code` + human gate) → `/wrap`.
- **Bundled `assets/`:** QC rubric, loudness/pitch helper scripts, `manifest.json`, git-ignored immutable `binaries/voice-v1.0.pth`.

## 3. Book / Serialized Translation
- **Unit of work:** One book or volume translated consistently.
- **Commands:** `/extract-terms` → `/approve-glossary` *(human gate)* → `/draft-chapters` (`bulk-free-ai` / strong AI) → `/edit-rtl` *(human editorial gate)* → `/wrap`.
- **Bundled `assets/`:** Style guide, RTL invariants, terminology checklist, build/validation scripts.

## 4. Subtitle-to-Novel Adaptation
- **Unit of work:** One movie/episode subtitle file adapted into cohesive prose.
- **Commands:** `/parse-scenes` (`code`) → `/lock-voices` *(human gate)* → `/draft-prose` (strong AI) → `/continuity-review` *(human gate)* → `/wrap`.
- **Bundled `assets/`:** Tone rubric, character-sheet schema, formatting validator.

*(This pattern works equally well for non-conversion recurring workflows such as recurring security audits, quarterly client proposals, or onboarding packs.)*
