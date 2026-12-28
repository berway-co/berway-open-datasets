# Norway road freight and removal services accounts

Sales, net margins and loss shares from Norwegian standalone accounts by activity and financial year.

Gold v86 snapshot 2026-12-28. 18 rows across 6 activity × period × size groups.
Published periods span 2023 to 2025. Some series have gaps.

[Research page](https://berway.co/en/research/norway-road-freight-accounts) · [Berway MCP](https://berway.co/mcp) · [Berway Open Logistics Datasets](https://github.com/berway-co/berway-open-datasets)

[CSV](https://berway.co/research/norway-road-freight-accounts.csv) · [JSON](https://berway.co/research/norway-road-freight-accounts.json)

## Sources and reuse

Berway derived the tables by matching the registers, computing statistics and suppressing small cells. Release terms are [NLOD 2.0](https://data.norge.no/nlod/en/2.0/).

- [Brønnøysund Register Centre · Enhetsregisteret](https://data.brreg.no/enhetsregisteret/api/dokumentasjon/en/) · [NLOD 2.0](https://data.norge.no/nlod/en/2.0/) · Berway load 2026-12-26 · source date 2026-12-26
- [Brønnøysund Register Centre · Regnskapsregisteret, structured annual accounts](https://data.norge.no/en/datasets/8132460c-91ab-3950-a54b-a54ee20c62e9/regnskapsregisteret) · [NLOD 2.0](https://data.norge.no/nlod/en/2.0/) · Berway load 2026-12-27 · source date 2026-12-27

The licence permits commercial and non-commercial reuse, including copying, redistribution and adaptation. Credit the sources, link to the licence where practicable, and avoid implying the sources endorse your reuse.

Suggested attribution

> Berway, Norway road freight and removal services accounts (2026-12-28). Derived from Brønnøysund Register Centre · Enhetsregisteret (2026-12-26), Brønnøysund Register Centre · Regnskapsregisteret, structured annual accounts (2026-12-27). https://berway.co/en/research/norway-road-freight-accounts

## Methodology

- Berway selected active legal entities in Gold v86 on 28 December 2026 and matched them to the named source registers. Earlier observations use this surviving cohort and its snapshot activity. Historical coverage includes the effect of companies entering and leaving the cohort.
- The principal SN2025 activity from Enhetsregisteret identifies road freight (49.410) and removal services (49.420).
- Use standalone (SELSKAP) accounts in NOK covering 1 January to 31 December. Include positive sales and a reported net result. Exclude company-years with conflicting figures. Net margin divides each company’s net result by sales, expressed as a percentage. Loss share is the percentage with a negative net result.
- Quartiles use equal company weights and linear interpolation. n counts companies contributing to the metric. Coverage is n divided by the full snapshot cohort for that activity and size band. Missing includes absent observations, unusable values and exclusions specific to the metric.
- Berway removed cells below 20 companies. A metric is withheld when its missing complement contains 1–19 companies. Both sides of a published loss share contain at least 20 companies. The export includes detailed groups without overlapping subtotals.

Compare the two activities within the same year. The coverage column reports the share of the current registry cohort contributing accounts for that year.

The snapshot describes Berway’s matched cohort. Activity codes describe registered business activity. Transport licensing requires separate evidence.

The SQL is available as `scripts/audit/research-2026-12-28.sql` in Berway. It requires the pinned Gold and source snapshot.
Release measures describe results from the snapshot date. This is a retrospective view of the current cohort.

## Schema

UTF-8 CSV with BOM and a JSON array contain the same rows. Empty CSV fields correspond to JSON null.
The key is period × activity × size_band × metric.

- `period` · Financial year closing on 31 December.
- `activity` · Activity classification code in the national register. Read it as text.
- `size_band` · `all` denotes an unstratified activity.
- `metric` · Measure identifier with scope and units defined in this README.
- `n` · Number of legal entities contributing to the published measure.
- `missing_n` · Snapshot cohort members without a usable contribution. Empty when coverage is complete or the row is a registry count.
- `coverage_pct` · Share of the snapshot cohort contributing to the measure, in percentage points. Empty for a registry count.
- `p25` · 25th percentile across contributing companies.
- `median` · 50th percentile across contributing companies.
- `p75` · 75th percentile across contributing companies.
- `value` · Legal-entity count or percentage of loss-making companies. Distribution rows use the quartile fields.

## Metrics

- `loss_share_pct` · Percent of contributing companies reporting a negative net result.
- `net_margin_pct` · Net result divided by positive sales, multiplied by 100.
- `sales_nok` · Sales revenue from standalone Norwegian accounts, in NOK.
