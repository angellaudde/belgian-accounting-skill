# Changelog

All notable changes to the `belgian-accounting` skill are documented here.

## [1.0.0] — 2026-05-15

First public release: a full read-only audit of the original skill was performed (verifying
a prior third-party review and adding an independent pass), then every issue was corrected
and the skill repackaged. See `docs/AUDIT.md` for the audit detail.

### Added
- **Single source-of-truth block** in `SKILL.md` ("Chiffres-clés volatils — source de
  vérité unique"), dated, per-domain, with explicit status tags `✅ en vigueur` vs
  `⚠️ PROJET 2026`. All reference files now point to it instead of restating figures.
- Convention note for "amortissements actés" sub-accounts (2XX9) in `pcmn-overview.md`.
- Caveat distinguishing **BNB deposit codes** from **PCMN account numbers** (e.g. 132).
- VAT-timing rule (no input VAT before holding a compliant invoice) anchored in
  `regles-evaluation.md` and referenced from `ecritures-courantes.md` §7.3.

### Fixed (accounting correctness)
- **Phantom account**: year-end doubtful-debt write-down said `407 → 408`; 408 does not
  exist in the chart. Now `400 → 407`, value reduction in **409**.
- **Opening/closing balance**: `890/892` corrected to `892/893` (closing) then
  `890/891` (reopening N+1).
- **Cotisation distincte** on the liquidation reserve moved from non-standard `6701` to
  chart-defined **`672`** ("Cotisation distincte / Afzonderlijke aanslag").
- **Précompte mobilier** (dividends/interest) moved from `453` ("Précompte
  professionnel") to chart-defined **`472`** ("Roerende voorheffing"); `472` was defined
  but previously never used.
- **VAT revision** claw-back no longer booked to `6404` (road tax); now a proper VAT
  regularization via 451/640.
- §7.3 "charge à imputer" rebooked **net of VAT** in 444 (no 411 before the invoice).

### Fixed (consistency & factual)
- VVPRbis rate contradiction removed (`independants.md` said 15 %, elsewhere 18 %); all
  files now defer to the source-of-truth block.
- Liquidation-reserve grandfathering date normalized (was 30/12/2025 vs 31/12/2025).
- 2026 "Arizona" figures (VVPRbis, liquidation reserve, company cars, meal vouchers,
  hotel VAT) re-framed as **draft pending Moniteur belge** instead of settled law.
- Added the post-2020 abolition of **fiscally accelerated declining-balance**
  depreciation (still allowed for accounting only).
- Reuse of accounts 101/108/109 as the sole-trader "compte de l'exploitant" now flagged.
- Duplicate "Produits à recevoir" label disambiguated (404 commercial vs 414 other).

### Fixed (portability & polish)
- Environment-specific tool names replaced with capability-based phrasing and graceful
  degradation (`web_search` → "recherche web si disponible"; `xlsx`/`docx` skill loading
  → "produce a file if a spreadsheet/document tool is available, else Markdown").
- Removed model-specific "Claude" references (neutral wording).
- Frontmatter `description` trimmed to **828 chars** (Agent Skills hard limit is 1024).
- Typos fixed ("TVA à récupérable" → "à récupérer"; "date encaisst" → "date encaiss.").

### Verification
- 11 files; SKILL.md 203 lines (< 500); 113 journal tables scanned, **0 double-entry
  imbalances**; spec-compliant `name` and folder layout.
