# AutoParts Supply Network — Master Data Governance & Quality Audit
 
Data quality is the foundation of every reliable analysis. This project audits
supplier and material data across three disconnected automotive manufacturing
systems, detecting naming inconsistencies, duplicate entities, null values,
and formatting errors that silently break spend and compliance reporting.
 
---
 
## Executive Summary
 
| Metric | Value |
|---|---|
| Data sources audited | 3 (Legacy ERP, Supplier Portal, Warehouse Receiving Log) |
| Total supplier name strings found | 362 |
| Estimated real, unique suppliers | 163 |
| Redundant name variants detected | 199 (55% of all strings) |
| Date formats coexisting in a single field | 4 |
| Material category inconsistencies | 13 variant labels for 6 intended categories |
| Portal suppliers with no matching ERP record | 46 |
 
**Bottom line:** more than half of the "distinct" supplier name strings in
this dataset are not actually distinct suppliers — they are the same
real-world entity, fragmented across three systems that were never designed
to talk to each other.
 
---
 
## Business Context
 
A mid-size automotive parts manufacturer manages supplier and material
information across three independent systems:
 
- **Legacy ERP** — the official system of record for purchasing, but rarely
  updated and inconsistently formatted (mixed casing, US-style dates)
- **Supplier Self-Service Portal** — a newer system where suppliers update
  their own information, introducing free-text variation and currency
  inconsistencies
- **Warehouse Receiving Log** — a manually maintained log where staff type
  supplier and material names by hand, with no validation rules
Because these systems were never harmonized, the same supplier can appear
under 5+ different name variants, and the same material category can be
labeled inconsistently depending on which system it originated from. This
directly affects two business-critical processes:
 
1. **Spend-by-supplier reporting** for Procurement and Finance — fragmented
   identities silently split one supplier's activity across multiple rows,
   understating true spend concentration and supplier risk exposure.
2. **Compliance and audit readiness** — suppliers that exist in the portal
   but were never formally onboarded into the ERP represent an audit gap
   that leadership would want flagged before an external audit.
This project simulates the diagnostic phase of a master data governance
initiative: identifying and quantifying these issues before any cleaning or
standardization rule is applied.
 
---
 
## Data Sources
 
| File | Description | Records |
|---|---|---|
| `suppliers_erp.csv` | Legacy ERP supplier export | 64 |
| `supplier_portal_export.csv` | Supplier self-service portal export | 75 |
| `receiving_log.xlsx` | Manually logged warehouse receiving entries | 2,000 |
| `materials_master.csv` | Parts/materials catalog | 20 |
 
All datasets are synthetic, generated to reproduce realistic master data
quality issues found in manufacturing supply chains (fragmented supplier
identities, inconsistent date/currency formats, and inconsistent category
hierarchies).
 
---
 
## Methodology
 
1. **Source-level completeness audit** — quantified missing values and null
   rates per column across all four sources.
2. **Format inconsistency detection** — identified coexisting date formats
   (`MM/DD/YYYY`, `YYYY-MM-DD`, `DD-Mon-YYYY`, and an ambiguous `DD/MM`
   pattern) and mixed currencies (MXN/USD) with no conversion applied.
3. **Supplier identity fragmentation analysis** — applied fuzzy string
   matching (`token_sort_ratio`, via `rapidfuzz`) with a greedy clustering
   algorithm to estimate how many distinct name strings collapse into the
   same real-world supplier.
4. **Category hierarchy audit** — checked the materials catalog for
   inconsistent casing, terminology, and missing hierarchy levels.
5. **Cross-source coverage gap analysis** — identified suppliers present in
   the portal with no plausible match in the ERP, flagging a potential
   audit/compliance risk.
**A note on method choice:** greedy fuzzy-name clustering is a reasonable
starting point for exploratory diagnosis, but it has a known limitation —
transitive matching errors, where two dissimilar names can end up in the
same cluster through a shared intermediate match. A production-grade
harmonization pipeline would address this with graph-based clustering
(connected components), multi-field record linkage (name + country +
category), and blocking strategies for scalability. That refinement is
addressed in the next stage of this project.
 
---
 
## Key Findings
 
| # | Issue | Evidence | Governance Impact |
|---|---|---|---|
| 1 | Supplier name fragmentation | 199 redundant name strings across 163 real suppliers | Breaks spend-by-supplier reporting |
| 2 | Inconsistent date formats | 4 formats coexisting in the receiving log alone | Blocks a unified supplier activity timeline |
| 3 | Mixed currencies, no conversion | MXN/USD mixed, ~5% missing | Misleading total spend figures |
| 4 | Inconsistent material categories | 13 category label variants for 6 intended categories | Breaks category-level spend analysis |
| 5 | Portal-only "shadow" suppliers | 46 suppliers with no ERP match | Audit / compliance risk |
| 6 | Missing critical fields | Nulls in supplier name, currency, and category fields | Reduces reliability of any downstream report |
 
---
 
## Recommendations
 
1. **Establish a single source of truth** for supplier identity, with the
   ERP as the system of record and a mandatory sync process for portal
   onboarding.
2. **Define a canonical category taxonomy** (fixed list of 6 top-level
   categories) and enforce it at data entry across all systems.
3. **Standardize date and currency capture** at the point of entry — a
   dropdown/validation rule in the receiving log would eliminate the
   4-format problem entirely.
4. **Implement a recurring supplier de-duplication process**, combining
   fuzzy name matching with country and category as secondary match
   signals to reduce false positives/negatives.
5. **Audit portal-only suppliers quarterly** to close the compliance gap
   before it surfaces in an external audit.
---
 
## Tech Stack
 
`Python` · `pandas` · `numpy` · `rapidfuzz` · `Jupyter Notebook` · `Power BI` *(governance dashboard — next stage)*
 
---
 
## Project Structure
 
```
├── raw_data/
│   ├── suppliers_erp.csv
│   ├── supplier_portal_export.csv
│   ├── receiving_log.xlsx
│   └── materials_master.csv
├── 01_data_quality_audit.ipynb      # this notebook — diagnostic phase
└── README.md
```
 
---
 
## Next Steps
 
This repository currently covers the **diagnostic phase** of the governance
project. The next stage (`02_harmonization_rules.ipynb`) defines and applies
the standardization rules — improved entity resolution, canonical category
mapping, and date/currency normalization — that resolve the issues
documented above, followed by a Power BI governance dashboard to monitor
data quality over time.
