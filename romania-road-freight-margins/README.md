# Romania road freight margins 2025

Five published aggregates from 2025 financial statements, including median net turnover in RON and median firm-level net margin.

## Coverage

Financial year 2025. Berway loaded the MFP statements on 2026-12-20 and published this snapshot as of 2026-12-21.

The release contains 5 rows in each format. The CSV uses UTF-8 with a byte-order mark. The JSON is an array of records with the same fields and values.

## Method

- ANAF v9 checks active legal entities for inclusion in the Berway cohort.
- Select public Berway companies with principal CAEN code 4941 and a financial record for 2025. Calculate median net turnover in Romanian lei (RON) for companies reporting turnover.
- For each company with positive net turnover and a known net result, divide net profit or loss by net turnover and multiply by 100. Take the median of those percentages, rounded to two decimal places.

- `financial_records` — Companies with a financial record
- `turnover_sample` — Companies reporting net turnover
- `median_turnover_ron` — Median net turnover (RON)
- `margin_sample` — Companies in the margin calculation
- `median_net_margin_pct` — Median net margin (%)

## Limitations

The principal activity code identifies the reporting group. It provides no evidence of a transport licence. Missing figures are excluded separately from each calculation. The release contains five aggregates only. ANAF v9 is used for cohort selection. Raw ANAF replies, identifiers and cohort membership lists are excluded.

## License and attribution

Source: Ministerul Finanțelor (Romanian Ministry of Finance), Situații financiare 2025, December 2026 update, under CC BY 4.0. Berway selected the CAEN 4941 cohort and calculated the published counts and medians.

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) · [Romanian Ministry of Finance · 2025 financial statements](https://data.gov.ro/dataset/sitfin2025_act2026)

## Berway

- [Canonical study](https://berway.co/en/research/romania-road-freight-margins)
- [Public Berway MCP](https://berway.co/mcp)
- Contact <aleksandr@berway.co>
