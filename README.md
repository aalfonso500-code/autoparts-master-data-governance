# AutoParts Supply Network — Master Data Governance & Quality Audit

Data quality is the foundation of every reliable analysis. This project audits
supplier and material data across three disconnected automotive manufacturing
systems, detecting naming inconsistencies, duplicate entities, null values,
and formatting errors that silently break spend and compliance reporting —
then designs and applies the standardization rules that resolve them, and
tracks the result in a Power BI governance dashboard.

---
 

## Executive Summary

| Metric | Before | After |
|---|---|---|
| Distinct supplier name strings | 362 | — |
| Resolved master supplier identities | — | 173 |
| Redundant name variants | 199 (55%) | — |
| Receiving log rows matched to a master supplier | — | 96.8% |
| Material category variants | 13 labels for 6 categories | 6 canonical categories (94.9% resolved) |
| Date formats coexisting in one field | 4 | 100% parsed |
| Currency consistency | Mixed MXN/USD, ~5% missing | 100% standardized to USD |
| **Composite Data Quality Score** | — | **97.2%** |
| Records still pending manual review | — | 64 |
| Portal-only suppliers with no ERP match (audit risk) | — | 46 |

**Bottom line:** more than half of the "distinct" supplier name strings in
this dataset were not actually distinct suppliers — they were the same
real-world entity, fragmented across three systems that were never designed
to talk to each other. Applying a structured harmonization process resolved
97.2% of that fragmentation, while transparently flagging the remaining
edge cases for manual governance review rather than hiding them.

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

This project covers the full governance lifecycle: **diagnose** the
fragmentation, **design and apply** the rules that resolve it, and
**monitor** the result going forward.

---

## Data Sources

| File | Description | Records |
|---|---|---|
| `raw_data/suppliers_erp.csv` | Legacy ERP supplier export | 64 |
| `raw_data/supplier_portal_export.csv` | Supplier self-service portal export | 75 |
| `raw_data/receiving_log.xlsx` | Manually logged warehouse receiving entries | 2,000 |
| `raw_data/materials_master.csv` | Parts/materials catalog | 20 |

All datasets are synthetic, generated to reproduce realistic master data
quality issues found in manufacturing supply chains (fragmented supplier
identities, inconsistent date/currency formats, and inconsistent category
hierarchies).

---

## Project Structure

```
├── raw_data/
│   ├── suppliers_erp.csv
│   ├── supplier_portal_export.csv
│   ├── receiving_log.xlsx
│   └── materials_master.csv
├── notebooks/
│   ├── 01_data_quality_audit.ipynb        # diagnostic phase
│   └── 02_harmonization_rules.ipynb       # standardization & entity resolution
├── supplier_mapping_table.csv             # output of 02 — variant → canonical lookup
├── master_receiving_log_harmonized.csv    # output of 02 — clean, analysis-ready dataset
│       
└── README.md
```

---

## Notebook 1 — Data Quality Audit (Diagnostic Phase)

`01_data_quality_audit.ipynb` quantifies the scale of the fragmentation
problem before any cleaning or harmonization rule is written.

**Methodology:**
1. Source-level completeness audit — missing values and null rates per column
   across all four sources.
2. Format inconsistency detection — coexisting date formats
   (`MM/DD/YYYY`, `YYYY-MM-DD`, `DD-Mon-YYYY`, and an ambiguous `DD/MM`
   pattern) and mixed currencies (MXN/USD) with no conversion applied.
3. Supplier identity fragmentation analysis — fuzzy string matching
   (`token_sort_ratio`, via `rapidfuzz`) with greedy clustering to estimate
   how many distinct name strings collapse into the same real-world
   supplier.
4. Category hierarchy audit — inconsistent casing, terminology, and missing
   hierarchy levels in the materials catalog.
5. Cross-source coverage gap analysis — suppliers present in the portal
   with no plausible match in the ERP.

**Key findings:**

| # | Issue | Evidence | Governance Impact |
|---|---|---|---|
| 1 | Supplier name fragmentation | 199 redundant name strings across 163 estimated real suppliers | Breaks spend-by-supplier reporting |
| 2 | Inconsistent date formats | 4 formats coexisting in the receiving log alone | Blocks a unified supplier activity timeline |
| 3 | Mixed currencies, no conversion | MXN/USD mixed, ~5% missing | Misleading total spend figures |
| 4 | Inconsistent material categories | 13 category label variants for 6 intended categories | Breaks category-level spend analysis |
| 5 | Portal-only "shadow" suppliers | 46 suppliers with no ERP match | Audit / compliance risk |
| 6 | Missing critical fields | Nulls in supplier name, currency, and category fields | Reduces reliability of any downstream report |

**A note on method limitations:** greedy fuzzy-name clustering is a
reasonable starting point for exploratory diagnosis, but it has a known
weakness — transitive matching errors, where two dissimilar names can end
up in the same cluster through a shared intermediate match. This limitation
is exactly what Notebook 2 addresses.

<img width="752" height="498" alt="image" src="https://github.com/user-attachments/assets/1ed6f5c8-1f48-43cd-8baa-0234c8279069" />


---

## Notebook 2 — Harmonization Rules (Standardization & Entity Resolution)

`02_harmonization_rules.ipynb` takes the issues quantified in the diagnostic
phase and defines the standardization rules that resolve them, producing a
single harmonized master dataset.

**What changes from Notebook 1:** instead of greedy fuzzy clustering, this
notebook uses **graph-based clustering** (`networkx` connected components),
which avoids the order-dependent bias and transitivity problem of the
original approach, and adds **multi-field matching** (name + country +
category) to flag low-confidence merges for manual review instead of
auto-merging them.

**Methodology:**
1. Build a name-similarity graph and resolve supplier identity via
   connected components (threshold = 78, tuned empirically).
2. Cross-check clusters against country/category metadata; flag clusters
   with conflicting metadata for manual review rather than trusting name
   similarity alone.
3. Select a canonical name per resolved supplier (ERP name takes precedence;
   longest variant as fallback for ERP-less suppliers).
4. Build the `supplier_mapping_table` — a reusable variant-to-canonical
   lookup.
5. Define a fixed 6-category taxonomy and map every raw category label to
   it, defaulting unmapped values to `"Uncategorized"` for manual tagging.
6. Normalize dates using a per-source parsing rule, and currency using a
   fixed FX rate to USD (missing currency is assumed USD — a documented
   assumption, not a silent one).
7. Join everything into `master_receiving_log_harmonized.csv`, the final
   analysis-ready dataset.
8. Validate the result with a before/after comparison and a composite Data
   Quality Score.

**Results:**

| Metric | Result |
|---|---|
| Raw name strings consolidated | 362 → 173 resolved identities |
| Supplier match rate (receiving log) | 96.8% |
| Category resolution rate | 94.9% |
| Date parsing success rate | 100% |
| **Composite Data Quality Score** | **97.2%** |
| Records left pending manual review | 64 |

**A note on honesty over polish:** the graph-based approach is more robust
than the greedy method, but it isn't perfect — in a small number of cases it
was *too* strict, splitting what should have been a single supplier into two
identities when their name similarity happened to fall just under the
threshold (e.g. `"ACME"` vs. `"ACME FASTENERS"`). This is a real,
observed limitation, not a hypothetical one, and it's exactly why production
entity-resolution pipelines always keep a human-in-the-loop review step
rather than trusting any single threshold completely.

**Outputs produced:**
- `supplier_mapping_table.csv` — the reusable variant-to-canonical lookup
  table
- `master_receiving_log_harmonized.csv` — the clean, analysis-ready dataset

<img width="786" height="495" alt="image" src="https://github.com/user-attachments/assets/b59312ca-7889-452f-8bf5-3538fa0dd696" />

---


**Tech used in the dashboard:** Power Query (data shaping), DAX measures
(`ALLEXCEPT` for row-context-aware counts, `SUMX` for spend calculations,
`DIVIDE` for safe ratio handling), Top N filtering, and conditional
formatting.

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
   signals, and routing low-confidence matches to manual review instead of
   auto-merging.
5. **Audit portal-only suppliers quarterly** to close the compliance gap
   before it surfaces in an external audit.

---

## Tech Stack

`Python` · `pandas` · `numpy` · `rapidfuzz` · `networkx` · `Jupyter Notebook`
· `Power BI` (Power Query, DAX)

---
 
## Next Steps
 
With the diagnostic, harmonization, and dashboard stages complete, potential
extensions include: a scheduled refresh simulation to demonstrate the Data
Quality Score trend over multiple cycles, a `recordlinkage`-based entity
resolution pass to compare against the current `networkx` approach, and a
short `docs/data_governance_framework.md` summarizing the rules as a
standalone policy document.

---

## Author

**Adrián Alfonso Rueda**
Data Analyst | Industrial Engineering background | Master Data & Process Analytics

[LinkedIn](...) · [GitHub](...)
