# Version History (`docs/versions/`)

Append-only history grouped by Major line (`v1/`, `v2/`, …), sorted by numeric SemVer (`v1.10 > v1.2`, `v1.1.1 > v1.1`):

- **Major versions (`docs/versions/vX/vX.0/<NN>-<slug>/`):** Sequentially numbered step subfolders (for example `01-language/`, `02-idea/`, `03-roadmap/`, `04-architecture/`). Unchanged steps in `v2.0+` are skipped (`⏭️`) with no folder created.
- **Minor versions (`docs/versions/vX/vX.Y/`, `Y > 0`) & Patch versions (`docs/versions/vX/vX.Y.Z/`):** Flat folders for fixes, targeted hotfixes, defect triage, or small iterations.

Inside any folder, files use sequential two-digit prefixes (`00-`, `01-`, `02-`, …). Published history records freeze permanently once the user responds or a follow-up numbered file opens; before any user response, pure formatting fixes explicitly requested by the user are allowed on the latest open assistant draft. Follow-ups after a response go in fresh numbered files. An active Build Journal updates live during its run and freezes at handoff.
