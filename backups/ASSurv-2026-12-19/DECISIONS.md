# ASSurv decision record · 19 December 2026

[Recovery guide](../../ASSURV-START-HERE.md) · [Evidence register](sources.tsv) · [Approved scenario figures](S1-S7-approved.pdf)

## Scope and editorial policy

- Keep ASSurv in the Nextflow repository as the authoritative project. Preserve the TeaNGS-inspired identity. Give General benchmarks and Assembly challenges equal prominence, with plasmid recovery the flagship challenge. Keep the original Ploptimizer archive separate.
- The long-term aim is independent replication of the Wick–Holt comparison and broader coverage of assembler configurations and references. The authors’ 500 simulated and 120 real read sets across eight workflows yield 4,960 published outcomes. The ASSurv subset contains 200 attempts on 50 simulated datasets. Matching identifiers alone cannot establish replication. Keep the 110 Standard records and the 48 read-order executions separate.
- Preserve evidence, versions, exclusions, citations, downloads and preliminary status. Use descriptive manuscript-style headings, quantitative statements with explicit denominators, and concise legends. Avoid overall rankings, winner scores, method-selection trees and top-of-page Nextflow notices. Emphasise the location and frequency of failures on comparable inputs.
- Preserve approved layouts until a revision is explicitly agreed. The 21 panels comprise six archived, three published, eleven illustrative and one schematic. Nine are eligible for the evidence-only preview. An approved illustration supplies no measured result. Keep the complete design collection out of the results website even though the backup is public.

## Definitions and presentation

- Completeness uses a single alignment spanning at least 99% of the reference molecule. Fully complete requires every molecule to qualify. Chromosome only requires a qualifying chromosome and at least one plasmid below threshold. Incomplete means the chromosome falls short. Distinguish empty from unassessed. Do not convert historical exact-match labels into these categories.
- Identity, contiguity, exact recovery, terminal representation and reproducibility address different questions. Do not infer a specific missing plasmid from a whole-assembly failure. Report distinct references separately from repeated observations.
- Use stacked bars for categorical outcomes, boxplots with individual observations for continuous measurements and individual points or numerical tables for small samples. Preserve editable SVG, vector PDF and high-resolution PNG. Require mobile access, accessible themes, expandable panels and individual evidence. Workflow selection and runtime controls remain pending in the fixed-artwork library.

## Locked general figures

| Figure | Decision |
|---|---|
| 01 | Use `docs/figures/approved/01-outcomes/Outcomes.png` from the recovered source. Retain “Unassessed runs by recorded status”, n/N including zeros and the compact caption. Preserve every attempted run. Do not restore the conversational heading or extra explanatory sentences. |
| 04 | Matched outcomes. Flye–Raven: 44/50 pairs had two nonempty assessments; 23 both complete, five Flye only, six Raven only, ten neither. One empty and five other missing assessments account for the exclusions. |
| 10, 11 | Separate published simulated and real seven-panel figures. A status, B chromosome contiguity, C plasmid contiguity, D chromosome identity, E maximum indel, F runtime, G peak memory. Keep the platform legend and workbook exceptions documented in the handover. |
| 12 | Expanded runtime by platform. Default to logarithmic time; offer linear. Keep seconds, categorical point positions and original-unit statistics unchanged when switching scales. |

The standalone WCFS1 sampling experiment was withdrawn from the main review. Sampling variation cannot establish identical-input determinism.

## Locked scenario layouts

Preserve archive identifiers even when the website groups scenarios by topic.

| Topic | Scenario and decision | Evidence status |
|---|---|---|
| Plasmids | S1C overall completeness and S1D case-by-workflow matrix lead; S1E chromosome and S1F plasmid contiguity support them. | Four illustrative layouts. |
| Plasmids | S2A relative coverage matrix and S2B individual contiguity points. The two archived references are insufficient for the final comparison. | Two illustrative layouts. Broader representation unresolved. |
| Reproducibility | S3A agreement within/across thread settings and S3B comparison criteria. Keep bytes, normalised sequence and reference outcomes distinct. Within-setting variation limits attribution. | 120 archived executions. |
| Plasmids | S4A by reference size and S4B by read length supersede the three-figure draft. Preserve individual complete, partial, no detected match and unassessed states. | Seven verified sizes; outcomes illustrative. The archived groups are examples. No revised read-length settings were approved. |
| Structure | S5A whole-assembly matrix and S5B terminal-alignment schematic. Chromosome completeness can coexist with unaligned terminal sequence. | One illustrative matrix and one schematic. |
| Read quality | S6A completeness matrix and S6B numerical identity table. The table supersedes the dot plot. Keep primary and supplementary groups separate. | Both approved as illustrations. |
| Reproducibility | S7A order comparison and S7B individual executions. Separate within-order variation from differences across orders. Missing circular comparisons are unavailable. | 48 archived executions. |

## Outstanding responsibilities

**Project lead and scientific team:** decide preliminary release timing, independent study scope, S2 breadth, S4 groups and whether the additional GC composition topic belongs in scope. Review available evidence before assuming reruns are necessary. Arrange independent scientific review, attribution, permissions, licence, author order and DOI responsibility.

**Reporting maintainers:** retain the approved checksums and evidence labels. Review independently supplied tables, provenance and exclusions. Connect future measured panels to validated data and implement remaining controls. The archived plotting sources reproduce 18 PNGs in the recorded environment; the three published panels were checked against file hashes. Rebuilding a site with fixed figures does not regenerate all measurements. Check edited artwork manually because the release guard recognises byte-identical copies only.

**Release status:** the live site at this checkpoint was preliminary 0.6.0. The reporting preview was not deployed. No new cluster executions were launched during the design review. Confirm the current deployment and repository history before any future release.
