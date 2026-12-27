# Georgia road freight carriers

Published regional counts for active road freight registrations in Georgia. Includes legal-entity counts and suppressed aggregate individual-entrepreneur counts.

## Coverage

GeoStat Statistical Business Register snapshot loaded into Berway Gold on 2026-12-19.

The release contains 11 rows in each format. The CSV uses UTF-8 with a byte-order mark. The JSON is an array of records with the same fields and values.

## Method

- Count active road freight registrations under NACE 49.41.0 by place of registration using the public Berway Gold aggregates.
- Gold suppresses regional individual-entrepreneur counts of one to four by subtracting them from both the regional total and the individual-entrepreneur count. The published count is zero in those cells. Regions with no remaining registrations are omitted.
- Compute legal entities as the published total minus the published individual-entrepreneur count. Divide the published individual-entrepreneur count by the published total and express the result as a percentage rounded to one decimal place.

- `region` — GeoStat registration region.
- `total_registered` — Active registrations in the published cohort after small-group suppression.
- `legal_entities` — Corporate count, calculated as total minus the published individual-entrepreneur count.
- `individual_entrepreneurs` — Aggregate individual-entrepreneur count. Zero may indicate suppression.
- `individuals_share_pct` — Published individual-entrepreneur share of post-suppression total, rounded to one decimal percentage point.
- `loaded_on` — UTC date Berway loaded the GeoStat snapshot.

## Limitations

A zero individual-entrepreneur count can represent a suppressed value. The study describes a register cohort and does not measure fleet size, vehicle authorisations or where companies operate. Both files contain regional rows only. Individual entrepreneur records and personal identifiers are excluded under ADR-0051.

## License and attribution

Source: National Statistics Office of Georgia (GeoStat), Statistical Business Register. Berway filtered and aggregated the source records. GeoStat permits commercial and noncommercial reuse with source attribution under its Terms of Use. The terms exclude third-party copyrighted material and generally exclude logos and trademarks.

[GeoStat Terms of Use](https://www.geostat.ge/index.php/en/page/monacemta-gamoyenebis-pirobebi) · [National Statistics Office of Georgia (GeoStat), Statistical Business Register](https://br.geostat.ge/)

## Berway

- [Canonical study](https://berway.co/en/research/georgia-road-carriers)
- [Public Berway MCP](https://berway.co/mcp)
- Contact <aleksandr@berway.co>
