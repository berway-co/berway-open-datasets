# France logistics company size and financial ratios

French logistics legal-unit counts, open establishment distributions and standalone accounts by NAF activity and reported workforce band.

Gold v86 snapshot 2026-12-28. 450 rows across 288 activity × period × size groups.
Published periods span 2014 to 2026-12-28. Some series have gaps.

[Research page](https://berway.co/en/research/france-logistics-size-financial-ratios) · [Berway MCP](https://berway.co/mcp) · [Berway Open Logistics Datasets](https://github.com/berway-co/berway-open-datasets)

[CSV](https://berway.co/research/france-logistics-size-financial-ratios.csv) · [JSON](https://berway.co/research/france-logistics-size-financial-ratios.json)

## Sources and reuse

Berway derived the tables by matching the registers, computing statistics and suppressing small cells. Release terms are [Licence Ouverte 2.0 / Etalab 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2-0).

- [INSEE · Base Sirene, legal units and establishments via Annuaire des Entreprises](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret) · [Licence Ouverte 2.0 / Etalab 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2-0) · Berway load 2026-12-27 · source date 2026-12-27
- [Ministry of the Economy (DGE/DNUM) · Ratios Financiers (BCE / INPI)](https://www.data.gouv.fr/datasets/ratios-financiers-bce-inpi) · [Licence Ouverte 2.0 / Etalab 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2-0) · Berway load 2026-12-27 · source date 2026-09-15

The licence permits commercial and non-commercial reuse, including redistribution and adaptation. Credit the original sources and their latest update dates, and avoid misleading others about the information, its source or its date.

Suggested attribution

> Berway, France logistics company size and financial ratios (2026-12-28). Derived from INSEE · Base Sirene, legal units and establishments via Annuaire des Entreprises (2026-12-27), Ministry of the Economy (DGE/DNUM) · Ratios Financiers (BCE / INPI) (2026-09-15). https://berway.co/en/research/france-logistics-size-financial-ratios

## Methodology

- Berway selected active legal entities in Gold v86 on 28 December 2026 and matched them to the named source registers. Earlier observations use this surviving cohort and its snapshot activity. Historical coverage includes the effect of companies entering and leaving the cohort.
- Use the legal unit’s principal NAF Rev. 2 activity and 2024 employee band from Sirene. Broad bands are 0–9, 10–49 and 50+ employees. Other workforce reference years and missing or unclassified bands are grouped as unknown. The same band is used across all accounts years.
- Count legal units and describe the distribution of open establishments per legal unit on the snapshot date. Establishments have a separate reporting denominator. The establishment figure is a per-company distribution.
- Use public BCE/INPI statements with a 31 December closing date. Select complete (C) before simplified (S) and exclude consolidated (K). The source provides a closing date. Period length is unavailable. Net margin and loss share use companies with positive turnover and a reported net result.
- Quartiles use equal company weights and linear interpolation. n counts companies contributing to the metric. Coverage is n divided by the full snapshot cohort for that activity and size band. Missing includes absent observations, unusable values and exclusions specific to the metric.
- Berway removed cells below 20 companies. A metric is withheld when its missing complement contains 1–19 companies. Both sides of a published loss share contain at least 20 companies. The export includes detailed groups without overlapping subtotals.

The historical rows show companies in the December 2026 snapshot grouped by their 2024 workforce band. Filing coverage varies by year and size band.

The snapshot describes Berway’s matched cohort. Activity codes describe registered business activity. Transport licensing requires separate evidence.

The SQL is available as `scripts/audit/research-2026-12-28.sql` in Berway. It requires the pinned Gold and source snapshot.
Release measures describe results from the snapshot date. This is a retrospective view of the current cohort.

## Schema

UTF-8 CSV with BOM and a JSON array contain the same rows. Empty CSV fields correspond to JSON null.
The key is period × activity × size_band × metric.

- `period` · Calendar year for accounts or ISO snapshot date for registry figures.
- `activity` · Activity classification code in the national register. Read it as text.
- `size_band` · 2024 French employee size band, including unknown. all denotes an unstratified activity.
- `metric` · Measure identifier with scope and units defined in this README.
- `n` · Number of legal entities contributing to the published measure.
- `missing_n` · Snapshot cohort members without a usable contribution. Empty when coverage is complete or the row is a registry count.
- `coverage_pct` · Share of the snapshot cohort contributing to the measure, in percentage points. Empty for a registry count.
- `p25` · 25th percentile across contributing companies.
- `median` · 50th percentile across contributing companies.
- `p75` · 75th percentile across contributing companies.
- `value` · Legal-entity count or percentage of loss-making companies. Distribution rows use the quartile fields.

## Metrics

- `legal_entities` · Number of legal units in the active matched cohort for the NAF class and workforce band.
- `loss_share_pct` · Percent of contributing companies reporting a negative net result.
- `net_margin_pct` · Net result divided by positive net turnover, multiplied by 100.
- `open_establishments` · Number of open establishments per legal unit, supplied by Sirene via the Annuaire des Entreprises projection.
