# Estonia logistics payroll taxes and taxable activity

Quarterly labour taxes, state taxes, taxable turnover and employment for Estonian logistics companies by EMTAK activity.

Gold v86 snapshot 2026-12-28. 269 rows across 77 activity × period × size groups.
Published periods span 2025-Q1 to 2026-Q3. Some series have gaps.

[Research page](https://berway.co/en/research/estonia-logistics-payroll-taxable-activity) · [Berway MCP](https://berway.co/mcp) · [Berway Open Logistics Datasets](https://github.com/berway-co/berway-open-datasets)

[CSV](https://berway.co/research/estonia-logistics-payroll-taxable-activity.csv) · [JSON](https://berway.co/research/estonia-logistics-payroll-taxable-activity.json)

## Sources and reuse

Berway derived the tables by matching the registers, computing statistics and suppressing small cells. Release terms are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and [EMTA Open Data terms](https://www.emta.ee/en/business-client/board-news-and-contact/news-press-information-statistics/statistics-and-open-data#open-data-of-the-estonian-tax-and-customs-board).

- [Centre of Registers and Information Systems (RIK) · e-Business Register](https://avaandmed.ariregister.rik.ee/en/terms-service) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · Berway load 2026-12-25 · source date 2026-12-24
- [Estonian Tax and Customs Board (EMTA) · Taxes paid, turnover and number of employees](https://www.emta.ee/en/business-client/board-news-and-contact/news-press-information-statistics/statistics-and-open-data#taxes-paid-turnover-and-number-of-employees) · [EMTA Open Data terms](https://www.emta.ee/en/business-client/board-news-and-contact/news-press-information-statistics/statistics-and-open-data#open-data-of-the-estonian-tax-and-customs-board) · Berway load 2026-12-27 · source date 2026-10-10

For the RIK source, credit the source, link to CC BY 4.0 and indicate changes. EMTA makes its open data available for use, reuse and sharing, including commercial use. The source-specific terms above apply to the inputs identified there.

Suggested attribution

> Berway, Estonia logistics payroll taxes and taxable activity (2026-12-28). Derived from Centre of Registers and Information Systems (RIK) · e-Business Register (2026-12-24), Estonian Tax and Customs Board (EMTA) · Taxes paid, turnover and number of employees (2026-10-10). https://berway.co/en/research/estonia-logistics-payroll-taxable-activity

## Methodology

- Berway selected active legal entities in Gold v86 on 28 December 2026 and matched them to the named source registers. Earlier observations use this surviving cohort and its snapshot activity. Historical coverage includes the effect of companies entering and leaving the cohort.
- RIK supplies the principal EMTAK 2025 code. EMTA supplies separate quarterly measures. Reported zeros are included in the relevant distribution.
- Taxable turnover includes purchases subject to reverse charge. EMTA uses the three most recent available VAT-return months when publishing each quarter. The April release, for example, uses December to February. Annual accounting revenue follows a different definition.
- Employment counts eligible employment-register entries at quarter-end. Labour and state taxes are amounts paid in EUR. Labour taxes measure payments to the tax authority. Gross wages and payroll expense require other data.
- Quartiles use equal company weights and linear interpolation. n counts companies contributing to the metric. Coverage is n divided by the full snapshot cohort for that activity and size band. Missing includes absent observations, unusable values and exclusions specific to the metric.
- Berway removed cells below 20 companies. A metric is withheld when its missing complement contains 1–19 companies. Both sides of a published loss share contain at least 20 companies. The export includes detailed groups without overlapping subtotals.

Compare matching EMTAK groups across release quarters. Use the coverage columns to identify where different measures draw on different numbers of companies.

The snapshot describes Berway’s matched cohort. Activity codes describe registered business activity. Transport licensing requires separate evidence.

The SQL is available as `scripts/audit/research-2026-12-28.sql` in Berway. It requires the pinned Gold and source snapshot.
Release measures describe results from the snapshot date. This is a retrospective view of the current cohort.

## Schema

UTF-8 CSV with BOM and a JSON array contain the same rows. Empty CSV fields correspond to JSON null.
The key is period × activity × size_band × metric.

- `period` · EMTA release quarter.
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

- `labour_taxes_paid_eur` · Labour taxes paid during the quarter, in EUR.
- `quarter_end_employees` · Eligible entries in the employment register at quarter-end per company.
- `state_taxes_paid_eur` · State taxes paid during the quarter, in EUR.
- `taxable_turnover_eur` · Taxable turnover reported by EMTA, including purchases subject to reverse charge, in EUR.
