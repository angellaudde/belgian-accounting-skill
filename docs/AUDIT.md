# Audit summary — belgian-accounting skill

Read-only audit performed 2026-05-15: a prior third-party review was verified for accuracy,
then an independent two-pass audit added further findings. All 11 files were read in full,
plus the sibling `belgian-tax` skill for cross-consistency. Every issue below was corrected
in v1.0.0 (see `CHANGELOG.md`).

## Part 1 — Verdict on the prior review

| # | Prior review claim | Verdict |
|---|--------------------|---------|
| 1 | Env-specific tool names (`web_search`, `xlsx`, `docx`) | Accurate evidence; severity reduced HIGH → MEDIUM. Extra hits found (cas-particuliers, cadre-legal). Fixed via capability phrasing. |
| 2 | Blurred tax boundary | Partially accurate → MEDIUM. Much "tax" content is required to *book the entry*; fixed by a sharper scope gate + hedging, not removal. |
| 3 | `890/892` inconsistency | Accurate — genuine error. Fixed. |
| 4 | Duplicated volatile values | Accurate **and understated**: drift had already produced a 15 %/18 % contradiction. Fixed via single source-of-truth. |
| 5 | Model naming + typos | Accurate; more instances found. Fixed. |

The review's stated strengths (bilingual framing, workflow decomposition, modular
references, freshness warnings) were confirmed.

## Part 2 — Additional findings the review missed

| ID | Severity | Finding |
|----|----------|---------|
| A | High/Critical | 2026 draft "Arizona" figures presented as settled law, contradicting the sibling `belgian-tax` skill which flags them "non voté / ne pas appliquer". |
| B | Medium | Cotisation distincte booked to non-standard `6701` vs chart's `672`. |
| C | Medium | VVPRbis 15 % vs 18 % self-contradiction across files. |
| D | Low/Med | "Amortissements actés" 3-digit (249) vs 2XX9 sub-accounts unreconciled in the chart. |
| E | Low/Med | §7.3 booked input VAT (411) on a not-yet-received invoice; contradicts `regles-evaluation.md`. |
| F | Low | Liquidation-reserve grandfathering date 30/12 vs 31/12. |
| G | Low | BNB-code vs PCMN-account number collisions (e.g. 132); 101/108/109 reused for sole traders. |
| H | Medium (spec) | Frontmatter `description` ≈1,100 chars — exceeded the 1,024 hard limit. |
| I | Pattern | Sibling skill's structured "Last verified" block is superior; pattern adopted. |
| J | Medium (recurring) | Précompte mobilier mis-booked to `453`; chart's `472` never used. |
| K | Medium (factual) | Declining-balance presented as fiscally available without the post-2020 abolition. |
| L | Medium | Phantom account `408` in SKILL.md year-end step. |
| M | Low/Med | VAT-revision claw-back booked to `6404` (road tax). |
| N | Low | Duplicate "Produits à recevoir" label (404/414); doubtful-debt RV base clarity. |

## Method notes

- Double-entry integrity: 113 journal tables scanned post-fix, 0 numeric imbalances.
- Decision (per skill owner): keep 2026 figures as **working hypotheses but strongly
  hedged** behind one dated source-of-truth block; skill stays **self-contained** (no
  cross-reference/dependency on the `belgian-tax` skill).
