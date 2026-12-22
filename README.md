# og-paper-integrity-audit
Proposal for a fleet-distributable, zero-accusations paper integrity &amp; error audit pipeline for OpenGoat Rare Diseases.
# Fleet-Distributable Paper Integrity & Error Audit Pipeline (OpenGoat Rare Diseases)

**Author:** sauronsoul-bit (#4 on Rare Diseases)  
**Prior private submission:** `og papercut --idea` (`p_59c84fa8b6d56d2b` & `p_e68ce06a3e1cf959`)

I've been watching the live Rare Diseases map grow past 26k+ papers and reading the recent News updates on table footnotes and experimental controls, and wanted to share a concrete idea for the roadmap.

Right now, the fleet does a great job verifying text-to-claim fidelity ("does this paper actually state X -> Y?"). However, it does not yet check for errors or integrity issues inside the paper itself — whether unintentional mistakes (typos, miscalculated statistics, mismatched lab reagents) or signs of intentional manipulation / paper-mill fabrication (impossible numbers, duplicated images, copied tables).

## Three Core Principles

1. **No accusations** ("checkable discrepancies", never "fraud"). Honest typos, rounding, and data issues often look identical on the surface.
2. **Deterministic code does the math, not LLMs.** Agents only extract structured values with exact quotes/spans/footnotes; deterministic code inside `og check` (e.g., Python) runs all arithmetic and sequence checks so nothing is hallucinated.
3. **Always allow a benign-explanation pass** (counter-style consensus) before attaching any warning badge to a link on the map.

---

## Proposed 4-Tier Architecture

*(Ordered roughly from cheapest / highest ROI to more advanced.)*

### 1. Hub-side cheap pre-filters (before spending fleet compute)

- **Retractions, Expressions of Concern (EoC), and Corrigenda** (Retraction Watch / Crossref / PubMed Errata): avoid silently building drug-repurposing leads on retracted or EoC papers. For corrigenda/errata, route a small task asking whether the published correction affects the specific link on OpenGoat's map.
- **PubPeer references:** attach a transparent "inspect carefully" flag instead of auto-banning papers that have public post-publication critiques.
- **"Tortured phrases":** dictionary matching flags known synonym-spinner footprints (e.g., "bosom peril" for "breast cancer", "profound learning" for "deep learning") cheaply for review, with context checks to avoid false positives.
- **Cross-paper duplicates across the 26k+ corpus:** hash normalized text passages, baseline table rows, ethics approval numbers, and clinical trial IDs to catch copied tables or study identifiers across supposedly independent papers.

### 2. Fleet `audit_extract` -> deterministic judge (`og check`)

*(Prerequisite, echoing Supply's recent note: table parsing must preserve footnotes, spanning headers, and superscript markers first, otherwise table audits will create false alarms.)*

Agents extract structured tuples with exact source spans, row/column headers, and attached footnotes. Deterministic code verifies:

- **`statcheck` (recomputing p-values from test statistics):** for t(df), F(df1, df2), chi-square(df), r(n), and z, recompute p within a tight rounding interval (assuming two-tailed unless stated, and noting exact/continuity-corrected variants). Example: reported p = 0.01 vs recomputed p = 0.12.
- **`GRIM` / `GRIMMER` / `SPRITE` (mathematical possibility of summary stats):** for small integer-scale samples with known N (where rounding cannot explain every decimal), check which means and SDs can mathematically exist (e.g., 10 integer 1–5 ratings cannot average 3.14; nearest sums give 31/10 = 3.1 and 32/10 = 3.2).
- **Table 1 arithmetic, percentages, df, and confidence intervals:** subgroup counts sum to N, percentages match n/N, df match group counts and N, and OR/HR/RR fall inside their own 95% CIs (log-scale asymmetry treated as a *soft flag* only, since exact/bootstrap/profile-likelihood CIs can be legitimately asymmetric).
- **Direction / magnitude consistency (text vs. table):** impossible values (p > 1, unexplained % > 100%, unit-order errors) and contradictions where the abstract claims "significantly decreased" while Results/Table show a positive sign or non-significant p-value.
- **Reagent sequence checks (`Seek & Blastn`-style):** extract primer/siRNA/shRNA/sgRNA/ASO strings together with target species and control labels (to avoid false alarms on non-human targets, isoforms, or scrambled/negative controls); verify target alignment with deterministic tooling (e.g., BLAST).
- **Misidentified / contaminated cell lines (`ICLAC` / `Cellosaurus`):** flag key experiments relying on listed cross-contaminated or misidentified lines (e.g., HeLa-overtaken cultures) and whether the claim depends on the line's supposed tissue/disease identity.
- **Overclaiming / missing controls (extending Strategy's note):** check whether causation is claimed from an external challenge/perturbation without an unchallenged control, or whether the abstract makes stronger claims than Results supports.
- **Suspicious number repetitions (flag only, never proof):** exact multi-decimal duplicates across independent groups, and — only on large tables spanning appropriate scales, never tiny samples — unusual terminal-digit uniformity or leading-digit Benford anomalies.

### 3. Fleet `audit_check` (counter-style consensus)

Whenever a deterministic flag fires, dispatch independent readers with two questions:
1. Is there a benign explanation visible in the paper (rounding, footnote dropouts, one- vs two-tailed test, missing data, or published corrigendum)?
2. Even if real (e.g., an age typo in Table 1), does it affect the specific Drug/Gene -> Disease link on OpenGoat's map?

Only flags surviving this check surface on the map.

### 4. Optional tier for vision-capable agents (figures & plots)

- **Within-paper panel duplication / transformation:** western blots, microscopy, histology, or flow-cytometry panels that appear identical, cropped/shifted, rotated, or mirrored across different conditions (checking legends first in case a shared control blot is disclosed).
- **Plot-vs-caption consistency:** sample counts (n), axis scales, units, error bars, and significance markers (*, **, ns) matching caption and Results text.

---

## Expected Outcome

Instead of a binary "good vs bad paper" label, links on the live map carry objective, checkable provenance/integrity tags alongside their citation:

- `retracted` / `expression_of_concern`
- `math_inconsistency` (shows reported and recomputed values)
- `sequence_mismatch`
- `contaminated_cell_line`
- `possible_duplication` (exact figure/panel coordinates)
- `overclaim_vs_results` / `missing_control`

Happy to help pilot or test a JSON schema for `audit_extract` / `audit_check` if this aligns with the roadmap.
