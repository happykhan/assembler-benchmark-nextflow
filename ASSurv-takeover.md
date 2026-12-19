# ASSurv · Project takeover notes

19 December 2026 · Assembly Surveillance · Development after preliminary release 0.6.0

## 1. Start here

**The reporting site is recoverable from GitHub. The independent scientific benchmark is unfinished.** The main risk in taking over is treating an approved layout, a published result or an archived status as a new ASSurv measurement. Keep those origins visible in every report.

[Repository](https://github.com/happykhan/assembler-benchmark-nextflow) · [Recovery guide](https://github.com/happykhan/assembler-benchmark-nextflow/blob/main/ASSURV-START-HERE.md) · [Dated backup](https://github.com/happykhan/assembler-benchmark-nextflow/tree/main/backups/ASSurv-2026-12-19) · [Live site](https://assurv.vercel.app/)

### First hour

1. **Get the right source.** From `backups/ASSurv-2026-12-19/`, download `source.zip`, `Handover.zip`, `ASSurv-preview.zip`, `HEAD.txt`, `README.md` and `SHA256SUMS`. A fresh checkout of the ordinary repository files alone will miss the newer reporting work. The backup commits added archives and documentation; they did not merge that work into the active code.
2. **Open the two previews.** Extract `Handover.zip`. Open `Handover/Review/figures/01.html` and `Handover/Results/index.html`. In the latter, follow “Benchmark figures and downloads”. Expect 21 figures in review and nine in results. Use `Handover/S1-S7-approved.pdf` to review all 16 scenario layouts together.
3. **Read the decisions** in [DECISIONS.md](https://github.com/happykhan/assembler-benchmark-nextflow/blob/main/backups/ASSurv-2026-12-19/DECISIONS.md). Check the [figure register](https://github.com/happykhan/assembler-benchmark-nextflow/blob/main/backups/ASSurv-2026-12-19/sources.tsv) before interpreting any panel.
4. **Choose the next milestone.** My recommendation is a reviewed, preliminary release of the nine evidence-backed figures while the research team works independently on missing evidence. No decision was made to publish this preview. Waiting for the complete study is also possible.
5. **Name the owners.** One person should own the result tables and assessment definitions, another the independent scientific review, and one the release. Record who approved what, the date, the source revision and any conditions.

### What I did and where I stopped

I audited the existing collections, reconstructed published summary counts, built and released the preliminary website, developed the figure studies with you, recorded approvals, built separate review and results previews, added evidence checks and tested recovery from GitHub. I did not launch new cluster jobs, complete an independent Wick–Holt replication, produce missing scenario measurements, obtain independent sign-off, register a DOI or deploy the new library.

This document covers project decisions and reporting recovery. It does not contain a biological execution protocol. The research team owns the outstanding scientific work. There is no demonstrated end-to-end execution plan covering all 21 panels in this checkpoint.

## 2. What exists and how it got here

### Project history

- **Original projects.** Ploptimizer remains a separate [historical archive](https://ploptimizer-assembly-benchmark-archive.vercel.app/scenarios). ASSurv is the newer reporting project. The Nextflow repository is the intended source of truth. The original archive was left unchanged.
- **Early audit.** All 110 Standard outcomes were accounted for and 2,210 source files checked. The early audit identified issues with reference labels, displayed counts, assessment status, scope and sign-off. Its checklist describes that earlier preview. Recheck those items against the release candidate before declaring them closed.
- **Public 0.6.0.** The site gained individual evidence, assembler profiles, dataset browsing, exports, citations and links between summaries and records. Version 0.4.0 documented molecule-level detail, 0.5.0 grouped the homepage outcomes, and 0.6.0 added contrasting examples linked to records. Those examples were selected for contrast; they cannot estimate species-level performance.
- **Design review.** Alternative atlases, boxplots and large-format previews led to five approved general figures and 16 approved scenario figures. Preserve the approved variants. The locked collection supersedes intermediate drafts and screenshots.
- **After 0.6.0.** Added the figure registry, release checks, private-review builder, nine-figure results library, matched-pair download, rendering checks, archived sources and documentation. This work was saved as a public GitHub backup. The production website was left unchanged during this phase.

### Which copy to trust

| Item | Purpose and limitations |
|---|---|
| `source.zip` | 514 working-tree files, including local reporting changes, documentation, approved exports and plotting sources. Extract to a new directory. No `.git` history inside. |
| `Handover.zip` | Ready-to-read previews, supporting documents, figure files and scenario PDF. Useful for reviewers. |
| `ASSurv-preview.zip` | Frozen public snapshot used as an input to the results builder. Leave it zipped and byte-identical. It is a different file from the production release ZIP. |
| `HEAD.txt` | Base revision before the working-tree edits: `aea20396c863fa8fa817956e9784925e68c9a6c8`. It cannot reproduce the development preview on its own. |
| `0f3ce13` / `6169bd1` | GitHub commits for the dated backup and the subsequent recovery guide, decisions, scenario PDF and evidence register. |
| `local-backups/ASSurv-2026-12-19/` | Additional local-only copy, including `history.bundle` and status information. The GitHub restore test did not depend on this directory. |

**Visibility:** the repository and backup are public. “Private review” is a label in the user interface; anyone with the public archive can read the examples. Do not put confidential material, credentials or unpublished restricted data in this folder. Keep a separate offline copy under institutional control.

## 3. Evidence inventory and checks on interpretation

### Keep the collections separate

| Collection | Scope | What the evidence supports |
|---|---|---|
| Wick and Holt v4 | 500 simulated and 120 real read sets, eight workflows | 4,960 published outcomes. Six real isolates, two platforms and ten subsets per isolate per platform. Published observations only. |
| ASSurv archived subset | 50 simulated identifiers, four workflows, 200 attempts | Comparisons within this subset. All 50 identifiers matched the workbook. Identifier overlap does not establish identical data, settings or assessment. |
| Standard collection | 55 simulated samples, five genomes, two workflows, 110 outcomes | Existing Standard summaries and individual evidence. The 110 observations are not another Wick–Holt cohort. |
| Ploptimizer S3 | 120 executions | Repeated-output comparisons. The summary table has 36 comparisons, including pooled comparisons, derived from those executions. |
| Ploptimizer S7 | 48 executions | Four workflows × four orders × three runs. Both panels use the same 48 runs. |

Keep the [published article](https://f1000research.com/articles/8-2138/v4) and [pinned workbook](https://github.com/rrwick/Long-read-assembler-comparison/blob/4bc676c4a5b01602abf1143bfefcaab4cc0dde97/results/Long-read_assembler_comparison.xlsx) with any independent review. All 16 published cohort/workflow outcome distributions were checked. The original workbook is external. Report the fractional Canu maximum indel at row 1047 and ambiguous Shasta entries at row 1140 with relevant exclusions. The workbook audit does not validate every plotted point or independent scientific equivalence.

### Figure 01 cross-check · archived counts out of 50 per workflow

| Workflow | Fully complete | Chromosome only | Incomplete | Empty | Unassessed |
|---|---:|---:|---:|---:|---:|
| Flye | 28 | 3 | 15 | 0 | 4 |
| Raven | 33 | 4 | 11 | 1 | 1 |
| Plassembler | 30 | 1 | 7 | 0 | 12 |
| Miniasm + Minipolish | 17 | 0 | 13 | 2 | 18 |

The unassessed counts split into unfinished runs and execution/assessment errors, respectively: Flye 1+3, Raven 0+1, Plassembler 4+8, Miniasm + Minipolish 0+18. Retain the full denominator when failures are common. The earlier homepage grouped some categories into “No verdict”; the approved figure keeps empty and unassessed separate.

### Terms used throughout

Completeness means a single alignment spanning at least 99% of a reference molecule. Fully complete requires all reference molecules to qualify. Chromosome only requires a qualifying chromosome and at least one plasmid below threshold. Incomplete means chromosome contiguity below threshold. Keep empty output and missing assessment separate. Total covered breadth, longest continuous span, identity, exact sequence equality, structural correctness and reproducibility describe different properties.

## 4. General figures and the rationale for each decision

**Figure 01 · Assembly completeness.** Use the exact approved `docs/figures/approved/01-outcomes/Outcomes.png`. Keep the heading “Unassessed runs by recorded status”, all n/N values including zeros and the short caption. Earlier conversational headings and extra explanations were rejected. The status breakdown explains why totals can differ substantially from the number assessed.

**Figure 04 · Matched outcomes.** Keep the Flye–Raven example. Pairing matters because the workflows do not have the same set of assessable cases. Only two nonempty assessments qualify. Of the six excluded pairs, one involved an empty assembly and five had another missing assessment. This explains the difference between 44 qualifying pairs and the 45 obtained by counting the empty output as an ordinary shortfall.

| A / B | Qualifying / 50 | Both complete | A only | B only | Neither | Excluded |
|---|---:|---:|---:|---:|---:|---:|
| Flye / Raven | 44 | 23 | 5 | 6 | 10 | 6 |
| Flye / Plassembler | 38 | 28 | 0 | 2 | 8 | 12 |
| Flye / Miniasm + Minipolish | 28 | 13 | 3 | 3 | 9 | 22 |
| Raven / Plassembler | 38 | 24 | 2 | 6 | 6 | 12 |
| Raven / Miniasm + Minipolish | 30 | 16 | 4 | 1 | 9 | 20 |
| Plassembler / Miniasm + Minipolish | 23 | 15 | 3 | 1 | 4 | 27 |

Source: `Handover/Results/figures/matched-pairs.tsv`. Each row uses its own qualifying set. Avoid ranking workflows across rows. The six-pair download is generated; the approved image shows one pair.

**Figures 10 and 11 · Published comparisons.** Keep simulated and real cohorts separate. Panel order: A assembly status, B chromosome contiguity, C plasmid contiguity, D chromosome identity, E maximum indel, F runtime, G peak memory. Use stacked status bars and boxplots with individual observations. Real-data panels distinguish ONT MinION with blue circles and PacBio RS II with orange diamonds. Preserve sample counts, units, exclusions and original attribution.

**Figure 12 · Runtime.** Retain the expanded platform comparison. Each platform contributed 60 read sets per workflow in the published study. Timings reflect the original hardware and versions. The planned interactive control defaults to logarithmic time and permits linear time. Preserve observations, horizontal point positions and statistics calculated in original units. The offline prototype demonstrated the interaction; the fixed library still needs the control.

**Withdrawn:** the standalone WCFS1 sampling experiment. The three plasmids recur across 15 samples per workflow. Repeated observations of those plasmids cannot support broad reference claims. Sampling variation is distinct from identical-input determinism. Preserve the original evidence and published panel C.

## 5. Scenario decisions · S1 through S7

Keep the archive identifiers. On the website, group S1/S2/S4 under plasmids, S3/S7 under reproducibility, S5 under structure and S6 under read quality. The older five live scenario pages have different scopes. GC composition is an additional topic outside the 21 approved figures. Existing differences among genomes complicate interpretation of GC associations.

### S1 · Error-free assembly — four illustrative layouts

S1C is the overall summary; S1D is the matched case matrix. S1E and S1F show chromosome and plasmid contiguity. The archived primary summary contains 60 attempts across 15 cases and four configurations. Cases include chromosome-only controls. The unit for a whole-assembly result is a case. The older exact-recovery labels cannot supply the agreed completeness counts. Do not restore superseded S1A/B variants.

### S2 · Relative plasmid coverage — two illustrative layouts

S2A is the completeness matrix; S2B shows individual contiguity observations. The historical primary study had 40 attempts and only two distinct plasmid references. The approved drawings explain the intended display. There was no agreement on the final breadth of reference representation. Count distinct accessions, source genomes, conditions and repeated observations separately.

### S3 · Repeated runs and threads — two archived figures

S3A compares sequence agreement within and across thread settings. S3B separates file bytes, normalised sequences and recovery classifications. Normalised output agreed in 12/12 comparisons at one thread, 11/12 at four threads and 9/12 across settings. Across settings, 8/12 were byte-identical and 12/12 retained the same recovery classification. A pooled difference alone cannot establish a thread effect. The published archive and `S3-comparisons.tsv` are the evidence for these figures.

### S4 · Plasmid size and read length — two illustrative layouts

The final two-part design replaces the three-panel draft and earlier exact-recovery figures. S4A orders reference sizes and uses stacked counts. S4B shows matched individual outcomes by read length. Keep complete, partial match, no detected match and unassessed separate. A failed assembly does not identify which molecule was missing. The reference sizes are verified; outcomes and example workflow letters are fictional. The 48 archived whole-assembly labels cannot assign individual outcomes.

The archive contains seven distinct plasmids spanning 3,478–175,879 bp. Earlier layouts repeated two of these in another input group. The final illustrative panels show the all-native group. The archived 1.5, 10 and 25 kb labels were retained for review. An alternative was discussed without approval. No final change to the experimental groups should be inferred from the artwork.

## 6. Remaining scenarios and reporting conventions

### S5 · Linear genomes — illustrative matrix and schematic

S5A follows the shared assembly matrix. S5B explains how terminal representation and chromosome contiguity can diverge. The schematic remains explanatory. A chromosome can meet the span threshold with an unaligned end; separate fragments may include both ends. Neither observation establishes correct repeat structure. The archive lists 36 primary attempts: 35 exact-match failures and one timeout in the individual records. Preserve that distinction when comparing the archive summary to its individual rows.

### S6 · Simulated sequencing errors — two illustrative layouts

S6A is the completeness matrix. **S6B is the numerical identity table.** The first dot plot proved difficult to compare and was superseded. The archived study had 24 primary and 12 supplementary attempts. Identity describes agreement within aligned sequence; completeness concerns the reference span. Empty and unassessed outputs have no identity value. The table's example percentages are fictional. Check future profile descriptions against the data owner's terminology.

### S7 · Read order — two archived figures

S7A summarises within-order and between-order agreement. S7B shows the individual outputs. Letters correspond to normalised output within a single row and criterion. Matching letters across different rows carry no meaning.

| Workflow | Ends retained: repeatable orders / 4; distinct outputs | Circular comparison: repeatable orders / 4; distinct outputs |
|---|---|---|
| Flye default | 1/4; 7 | 4/4; 1 |
| Flye meta | 1/4; 7 | 3/4; 3 |
| Raven | 4/4; 4 | Unavailable |
| Plassembler long | 4/4; 3 | 4/4; 1 |

A repeatable order has agreement in all three executions. The distinct-output count covers 12 executions per workflow. Raven lacked complete circularity information. Within-order variation limits attribution to ordering. This comparison concerns output agreement, independent of assembly completeness.

### Visual and editorial rules

- Preserve the TeaNGS-inspired ASSurv identity. Give general benchmarks and assembly challenges equal prominence. Plasmids are the flagship challenge. Keep the homepage free of Nextflow notices.
- Use manuscript-style headings, quantitative statements, units, n/N denominators and concise captions. Give readers individual evidence and downloads. Avoid winner scores and decision trees.
- Use stacked bars for categorical outcomes. For continuous values use boxplots with observations when warranted; prefer individual points or a numerical table for very small groups. Preserve vector PDF, editable SVG and high-resolution PNG. Maintain theme support, keyboard access and mobile usability.
- Retain the approved artwork until an explicit revision is agreed. Label preliminary evidence, published observations, archived measurements, illustrations and diagrams. A digest proves file integrity; it cannot validate a scientific conclusion.

## 7. Engineering map for the next maintainer

All paths below are relative to the **extracted source**. Keep the versioned approved directory immutable. Work in a separate development checkout or branch. Review and merge the recovered reporting changes deliberately; the backup commits alone do not integrate them.

| Path | Role |
|---|---|
| `docs/assurv-handover.md` | Short current plan, responsibilities, evidence gaps and environment. |
| `docs/assurv-scenario-review.md` | Scenario decisions, denominators and differences from live pages. |
| `docs/assurv-visualisation-decisions.md` | Locked designs, withdrawn options and shared display rules. |
| `docs/assurv-publication.md` | Historical releases and digests. Check the hosting provider for the current deployment before relying on any ID. |
| `docs/assurv-completion-audit.md` | Historical audit of the earlier Standard preview. Use as a regression checklist. The 0.2.0 release plan is historical too. |
| `docs/figures/approved/` | Approved PNG/SVG/PDF files, selected TSVs, Figure 01 renderer and `SHA256SUMS`. |
| `docs/figures/renderers/` | Matched-figure and scenario plotting sources, including the S3 archive input. Some renderers deliberately contain fictional values. |
| `reporting/figure_evidence.py` | Inventory, evidence classifications, asset checksums and guard against identical review artwork in results builds. |
| `reporting/figure_library.py` | Titles, captions, provenance, review/results selection, download links and static figure pages. |
| `reporting/matched_summary.py` | Generates all six matched comparisons from the frozen table. Rejects duplicate, invalid or unmatched observations. |
| `reporting/verify_artwork.py` | Renders into temporary storage and compares PNG pixels and the S3/S7 summary files. |
| `reporting/release_site.py` | Checks the frozen input, study digests, row counts, unchanged records and restricted artwork. Requires a fresh destination. |
| `reporting/current_site.py`, `reader.py`, `explorer.py` | Site generation, narrative views, profiles, evidence links, downloads and version metadata. |
| `reporting/current_assets/` | Styles, theme, figure controls and exports. `library.js` and `library.css` support navigation and enlargement. |
| `reporting/studies/` | Frozen TSV and JSON metadata for the ASSurv subset and the read-order archive. The filename `wick-holt.tsv` refers to the 200-attempt subset. |
| `reporting/wick_holt_audit.py`, `wick_holt_figures.py` | Published workbook checks and plotting work. The approved exports remain the visual reference. |
| `tests/` | Reporting tests, figure inventory, matched-pair checks and browser checks in `tests/browser/`. |

The library copies fixed artwork. Editing the TSV alone will not redraw figures or update all prose. Some captions and example counts are literal strings. Treat data, artwork, captions, denominators, accessible equivalents and downloads as one review unit.

## 8. Recovery, tests and release checks

From a fresh copy of the dated backup directory, verify the original manifest and extract into a new directory. The later decision record, scenario PDF and register were added in a subsequent Git commit, outside the original manifest.

```sh
shasum -a 256 -c SHA256SUMS
unzip source.zip -d restored
cd restored
python3 -m reporting.figure_evidence > ../figure-evidence.tsv
python3 -m reporting.matched_summary > ../matched-pairs.tsv
python3 -m unittest discover -s tests -p 'test_figure*.py'
python3 -m unittest discover -s tests -p 'test_current_site.py'
python3 -m reporting.figure_library ../rebuilt-review
python3 -m reporting.release_site ../ASSurv-preview.zip ../rebuilt-results
```

Open `../rebuilt-review/figures/01.html` and `../rebuilt-results/index.html`. A different output directory is required for each rebuild. For a quick evidence check, confirm that S6B is the numerical table in review, S6 is absent from the results library, and Figure 04 links to all six pairs.

**Optional artwork verification** from `restored`: `python3 -m reporting.verify_artwork`. To audit the external workbook too, append `--workbook /path/to/wh-results.xlsx`. The recorded environment used macOS, Python 3.14.6, Matplotlib 3.10.8, NumPy 2.4.2, Pillow 12.1.1 and PyPDF2 3.0.1. Rendering backend and font differences matter. Forcing Agg produced a three-pixel height difference for S2B here; the original macOS backend reproduced it exactly. Investigate discrepancies before replacing any approved file or checksum.

### What passed, and when

| Checkpoint | Recorded result |
|---|---|
| Production 0.6.0 | 10 tests, 4,901 link checks, 84 live browser checks and 707 hosted payload hashes. Historical release evidence. |
| Figure-library development | 60 figure page checks across desktop/mobile; 84 broader site checks across both themes. The subsequent Figure 04 change had eight targeted browser checks. |
| Final archived results preview | 751 files, 750 payload hashes, 5,237 internal links. |
| Final archived review | 91 files, 785 internal links, all 21 figures. |
| Fresh GitHub restore | 14 reporting tests passed. Both builds completed with zero link errors. |
| Artwork and workbook | 18 matching PNGs: 01, 04 and S1–S7. Figures 10–12 had file-hash checks only. The separate workbook audit counted 4,960 published outcomes. |

**Failure triage:** if the pinned input is rejected, check that you have the original `ASSurv-preview.zip`. If artwork checks fail, compare the original approved files and manifest before debugging rendering. If the review shows an older S6 dot plot, check which archive or generator you opened. Never bypass a checksum or overwrite the approved files merely to make a build pass.

## 9. Prioritised work left to do

### Priority 1 · Preserve the working baseline

- [ ] Keep an offline copy of all three ZIPs and the manifest. Confirm the reporting build on a second machine. The successful restore was from GitHub on the original macOS environment.
- [ ] Create a reviewed development revision of the recovered reporting changes. Keep backup archives separate from the site's deployable output. Compare against any commits after this checkpoint before merging.
- [ ] Record the current live deployment, source revision and rollback destination from the hosting account. The historic notes contain inconsistent deployment identifiers. No deployment ID is assumed current here.

### Priority 2 · Decide the evidence scope

- [ ] Decide whether the next update is the nine-figure preliminary release or a later full study. Name an independent reviewer. Confirm licences and rights for archived material, the workbook, figures and source-table downloads.
- [ ] Ask the data owner for a read-only inventory of existing shareable result tables, definitions, provenance, exclusions and gaps. Start with evidence already held. The design review established no blanket requirement to rerun everything.
- [ ] Record decisions on independent study scope, S2 representation, S4 groups and the optional GC topic. The research team is responsible for scientific execution and review. Confirm ownership and storage independently; raw data and cluster files are outside this backup.
- [ ] Review the historical audit's flagged issues: distinct reference labels, visible missing outcomes, correct counts in tables and exports, and scope at the point of comparison. Verify with the actual candidate, not the historic checklist alone.

### Priority 3 · Finish reporting engineering

- [ ] Replace hard-coded example captions with reviewed data-derived summaries where practical. Retain explicit missingness and test denominator changes. Prevent fictional records from entering a results build. The existing digest guard catches identical copies, including renamed files; it cannot identify every edited or re-encoded illustration.
- [ ] Complete workflow selection and runtime controls. Verify the same statistics and points across scales. Add accessible text/table alternatives for dense figures. Check full-size images, navigation, theme, keyboard operation, mobile layout, links and downloads.
- [ ] The reporting layer still needs a reviewed way to ingest new evidence and regenerate relevant panels. Treat approved layouts as visual references. Keep raw scientific materials and private working documents out of public release directories.

### Priority 4 · Release only with explicit approval

- [ ] Assign a new version, check citations, authorship and licences, and record dated scientific sign-off. Agree on a DOI depositor and institutional repository arrangements. No DOI registration was completed.
- [ ] Repeat tests on the final candidate, archive its exact source revision, release ZIP, manifest and verification report. Publish only the reviewed results output. Compare hosted payloads with the manifest and retain the prior deployment for rollback.

## 10. Handoff forms and continuity

### Message to the research team

> ASSurv has 21 approved visualisations. Nine use existing evidence, eleven contain fictional examples and one is explanatory. Please identify the owner of each available result collection and share a read-only link to the versioned summary tables that can be reviewed. Include the source, units, denominators, exclusions, assessment definitions, limitations and redistribution permissions. Please flag which results are historical, independently obtained or still unavailable. We need an independent review of the claims and evidence before publication. Please keep confidential data and credentials outside the public repository.

### Record one entry per decision

| Field | What to record |
|---|---|
| Date and owner | Named decision maker and reviewer; review date and status. |
| Scope | Figure IDs, source version, affected views and downloads. |
| Decision | Accepted change, reason and superseded alternative. |
| Evidence | Link to the frozen table, digest, definitions, exclusions and limitations. |
| Verification | Tests, compared counts, reviewed captions and remaining risks. |
| Release | Commit, release identifier, approval date and rollback reference. |

### What is outside the backup

The chat transcript, exploratory drafts outside the repository, ignored local caches, raw read archives, cluster work directories, credentials and hosting accounts are outside this snapshot. The published workbook has a pinned external source. The original review scripts and approved assets covered by the snapshot are preserved in the extracted source. No external service, cluster quota or account access should be assumed to persist.

### Reference digests · SHA-256

Use the GitHub manifest for the full backup. The following identify the principal files and prevent confusion between the frozen input and the historical production artifact.

```text
source.zip
4a64fc6e2a7383a011035ca71c065d17c2323ff044d2a37bc7a8a8849c94297f
Handover.zip
2869d7b38b260465b834e0a7da59383530d55750b36bcc5029b3a5d30dc17404
ASSurv-preview.zip
4f85d557e3cabfe1ded1d49baabcb86a94f18622035fa5fcb7e7e42e524ec6c7
Authors' external workbook
70e58b3d32ec6fed30a86ec9f7bdd1f486a467b5f44b6c46d0fb6094acad4df0
Historical 0.6.0 production ZIP
cc2feedbaf36ddfcf757c42c8ab5fa6ea9df5f232a1b41309f9b529cf8ec9956
```

**For the next maintainer:** begin with `ASSURV-START-HERE.md` on GitHub. Check for newer decisions before acting on this dated record. Preserve the original checkpoint and keep future notes in version control.
