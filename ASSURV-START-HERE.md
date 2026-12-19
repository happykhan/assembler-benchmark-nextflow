# ASSurv · Assembly Surveillance — project decisions and recovery

**Project takeover notes:** [Read online](ASSurv-takeover.md) · [Download the 10-page PDF](ASSurv-takeover.pdf). Includes a first-hour checklist, evidence tables, the rationale for the approved figures, a reporting code map, recovery checks, open questions and a prioritised task list.

**Checkpoint: 19 December 2026, after preliminary release 0.6.0.** Start here if the laptop or chat history is unavailable. The [dated backup](backups/ASSurv-2026-12-19/) contains the reporting development snapshot. The repository’s ordinary source tree at the time of backup predates that work. **Recover from `source.zip`** to resume reporting development.

| Need | Open |
|---|---|
| Approved scenario designs | [16-page S1–S7 PDF](backups/ASSurv-2026-12-19/S1-S7-approved.pdf) |
| All five general figures and 16 scenario figures | [Evidence register](backups/ASSurv-2026-12-19/sources.tsv) · [Handover.zip](backups/ASSurv-2026-12-19/Handover.zip) |
| Decisions, owners and unresolved questions | [Decision record](backups/ASSurv-2026-12-19/DECISIONS.md) |
| Frozen development files and approved artwork | [source.zip](backups/ASSurv-2026-12-19/source.zip) |
| Frozen input required for the results website | [ASSurv-preview.zip](backups/ASSurv-2026-12-19/ASSurv-preview.zip) |

## Resume without the original machine

1. Download the [repository at this checkpoint](https://github.com/happykhan/assembler-benchmark-nextflow/tree/0f3ce133c2bd550b449b30bd425e0e28ac01cdc0/backups/ASSurv-2026-12-19) or use the backup folder in a fresh clone. Keep the original archives unchanged. Verify `SHA256SUMS` from that directory.
2. For reading only, unpack `Handover.zip`. Open `Handover/docs/assurv-handover.md`, then `Handover/Review/figures/01.html` for design review or `Handover/Results/index.html` for the results preview. The archive is public. “Private review” in the interface describes editorial status and provides no access control.
3. For development, extract `source.zip` into an **empty** folder. Review `docs/assurv-handover.md`, `docs/assurv-scenario-review.md`, `docs/assurv-visualisation-decisions.md` and `reporting/README.md`. The 0.2.0 release plan is historical. Keep the older live pages separate from the newly approved designs.
4. The following reporting checks were tested with Python 3.14 on macOS. Run from the dated backup directory with fresh output paths:

```sh
shasum -a 256 -c SHA256SUMS
unzip source.zip -d restored
cd restored
python3 -m unittest discover -s tests -p 'test_figure*.py'
python3 -m unittest discover -s tests -p 'test_current_site.py'
python3 -m reporting.figure_library ../rebuilt-review
python3 -m reporting.release_site ../ASSurv-preview.zip ../rebuilt-results
```

**Restore test:** a fresh GitHub clone, without the original workspace, passed 14 tests. The review build produced 91 files and checked 785 links. The results build produced 751 files and checked 5,237 links. Both reported zero errors. This verifies recovery of the reporting site. It does not certify independent scientific replication.

The backup excludes the chat transcript, ignored caches, raw reads, cluster work directories, credentials and deployment accounts. The original published workbook is external; the handover links to a pinned revision and `reporting/wick_holt_audit.py` records the expected digest. The documents capture agreed decisions and open issues rather than every exploratory draft. Record future decisions in versioned documentation and link newer checkpoints here.
