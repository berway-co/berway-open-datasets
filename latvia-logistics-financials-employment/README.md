# Latvia logistics financials and employment

Standalone accounts and annual average employment for Latvian logistics companies, broken down by NACE class and year.

Gold v86 snapshot 2026-12-28. 53 rows across 26 activity × period × size groups.
Published periods span 2022 to 2025. Some series have gaps.

[Research page](https://berway.co/en/research/latvia-logistics-financials-employment) · [Berway MCP](https://berway.co/mcp) · [Berway Open Logistics Datasets](https://github.com/berway-co/berway-open-datasets)

[CSV](https://berway.co/research/latvia-logistics-financials-employment.csv) · [JSON](https://berway.co/research/latvia-logistics-financials-employment.json)

## Sources and reuse

Berway derived the tables by matching the registers, computing statistics and suppressing small cells. Release terms are [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

- [Register of Enterprises of the Republic of Latvia (UR) · Company Register](https://data.gov.lv/dati/dataset/uz) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · Berway load 2026-12-25 · source date 2026-12-25
- [Register of Enterprises of the Republic of Latvia (UR) · Annual report financial data](https://data.gov.lv/dati/dataset/gada-parskatu-finansu-dati) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · Berway load 2026-12-27 · source date 2026-12-27
- [State Revenue Service (VID) · Taxes and employment by tax year](https://data.gov.lv/dati/lv/dataset/komersantu-ieprieksejos-tris-taksacijas-gados-samaksato-vid-administreto-nodoklu-kopsummas) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · Berway load 2026-12-25 · source date 2026-12-25

Suggested attribution

> Berway, Latvia logistics financials and employment (2026-12-28). Derived from Register of Enterprises of the Republic of Latvia (UR) · Company Register (2026-12-25), Register of Enterprises of the Republic of Latvia (UR) · Annual report financial data (2026-12-27), State Revenue Service (VID) · Taxes and employment by tax year (2026-12-25). https://berway.co/en/research/latvia-logistics-financials-employment

## Methodology

- Berway selected active legal entities in Gold v86 on 28 December 2026 and matched them to the named source registers. Earlier observations use this surviving cohort and its snapshot activity. Historical coverage includes the effect of companies entering and leaving the cohort.
- UR establishes corporate status. The VID extract supplies the snapshot NACE Rev. 2.1 class and annual average employees. The number of employees is the company’s annual average as reported by VID. The table describes its distribution across companies.
- Financial rows use UR standalone EUR statements covering 1 January to 31 December. Include accounts with positive net turnover and a known net result. Conflicting figures for one company-year are excluded. Net margin is 100 × net result divided by net turnover. Loss share is the percentage of those companies with a negative net result.
- Quartiles use equal company weights and linear interpolation. n counts companies contributing to the metric. Coverage is n divided by the full snapshot cohort for that activity and size band. Missing includes absent observations, unusable values and exclusions specific to the metric.
- Berway removed cells below 20 companies. A metric is withheld when its missing complement contains 1–19 companies. Both sides of a published loss share contain at least 20 companies. The export includes detailed groups without overlapping subtotals.

Compare net turnover and net margins across classes and years. The employment rows have their own reporting year and coverage.

The snapshot describes Berway’s matched cohort. Activity codes describe registered business activity. Transport licensing requires separate evidence.

The SQL is available as `scripts/audit/research-2026-12-28.sql` in Berway. It requires the pinned Gold and source snapshot.
Release measures describe results from the snapshot date. This is a retrospective view of the current cohort.

## Schema

UTF-8 CSV with BOM and a JSON array contain the same rows. Empty CSV fields correspond to JSON null.
The key is period × activity × size_band × metric.

- `period` · Calendar year of the observation.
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
- `net_margin_pct` · Net result divided by positive net turnover, multiplied by 100.
- `net_turnover_eur` · Net turnover reported in standalone UR accounts, in EUR.
- `vid_average_employees` · Annual average number of employed persons per company reported by VID.
