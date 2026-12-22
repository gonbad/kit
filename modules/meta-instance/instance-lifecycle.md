# Instance Lifecycle, Asset Linking & Evolution

## 1. Pre-Opened Minor-Version Instance Cycle *(Default)*

> **Honest maturity note:** `[full return trip still under live validation]` — opening the Minor version first simplifies live tracking during real instance runs; classic post-instance `/evolve` remains available as an equal option.

1. Open the next Minor version **`v1.X`** (branch `v1.X`, folder `docs/versions/v1/v1.X/`) *before* spawning the next instance.
2. Run `new-instance [slug]` creating sibling **`../instances/<slug>/`** (refusing to overwrite non-empty folders; destination overridable).
3. Copy all lightweight files fresh, pre-fill `input/`, stamp `docs/status.md`, initialize silent local Git, and record the instance in `docs/living/instances.md` linked to `v1.X`.
4. Run the Instance independently through its final wrap-up step (populating secret-free `docs/instance-feedback.md`).
5. Feed `docs/instance-feedback.md` straight back into the open **`v1.X`** folder to converge updates and release the next `Instance Kit` SemVer (`1.0.0` → `1.1.0` / `2.0.0`) before merging `v1.X` → `main`.

## 2. Heavy Binary Portability (`Smart Hybrid` vs. `Full Copy`)

- Name heavy binaries immutably with versions (for example, `model-v1.0.pth`) and track checksums in `assets/manifest.json`.
- **Smart Hybrid *(default on same filesystem)*:** Link `<target>/assets/binaries/<file>` via a relative symlink resolved from `<target>/assets/binaries/` (under default `../instances/<slug>/`: `../../../../<project-folder>/deliverables/instance-kit/assets/binaries/<name>-vX.Y.<ext>`) so multiple Instances avoid bloat and newer `-v1.1` models never mutate older runs.
- **Full Copy *(override)*:** Copy binaries directly and verify `SHA-256` whenever cross-filesystem or standalone archival portability matters.

## 3. Host-Sandbox Fallback

If the active AI host restricts writing outside the repository root, print one self-contained shell script block that performs the copy/symlink, metadata stamp, and silent local `git init`, then wait for user confirmation before marking the instance active in `docs/living/instances.md`.

## 4. Four-Layer Feedback Triage (`evolve`)

Classify every finding from `docs/instance-feedback.md` cleanly before patching:
1. **Instance-local quirk** → stays inside that Instance only.
2. **Domain rule / checklist gap** → update `docs/living/rules.md` & `assets/rules.md`.
3. **Pipeline / step / asset / test gap** → update `docs/living/pipeline.md`, commands, `tests/`, `tools/`, or immutable versioned `binaries/`.
4. **Template / module flaw** → log sanitized note in `docs/feedback/YYYY-MM-DD-<slug>.md`.
