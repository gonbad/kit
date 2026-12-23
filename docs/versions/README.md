# Version History (`docs/versions/`)

Append-only history grouped by Major line (`v1/`, `v2/`, …), matching Git branches 1-to-1:

- **Major versions (`docs/versions/vX/vX.0/<NN>-<slug>/`):** Sequentially numbered stage folders (for example `01-language/`, `02-idea/`, `03-roadmap/`, `04-design-preview/`). Unchanged steps in `v2.0+` are skipped (`⏭️`) with no folder created.
- **Minor versions (`docs/versions/vX/vX.Y/`, `Y > 0`):** Flat folders for fixes, small features, defect triage, or refinements.

Inside any folder, files use sequential two-digit prefixes (`00-`, `01-`, `02-`, …). Published history records freeze permanently once the user responds or a follow-up round opens; before any user response, pure formatting or readability fixes to the latest open analysis file are permitted when explicitly requested by the user. Follow-ups after a response go in fresh numbered files. An active Build Journal updates live during its run and freezes at handoff.
