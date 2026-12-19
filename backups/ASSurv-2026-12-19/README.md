# ASSurv reporting backup · 19 December 2026

Public development snapshot. The review collection includes fictional data and a schematic. Only the results preview excludes those figures. Neither preview is a new production release.

- `Handover.zip`: extract and open `Handover/docs/assurv-handover.md`. The review starts at `Handover/Review/figures/01.html` and the results preview at `Handover/Results/index.html`.
- `source.zip`: 514 files from the working tree, including uncommitted reporting changes. Extract into a fresh directory. Excludes Git metadata, ignored caches, cluster storage and local backups.
- `ASSurv-preview.zip`: frozen public input for the site builder. Keep the archive intact.
- `HEAD.txt`: base commit before the local changes. History is available in this repository.

Run `shasum -a 256 -c SHA256SUMS` in this folder to verify the files before use.
