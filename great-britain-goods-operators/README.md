# Great Britain goods vehicle operators

Three published aggregate metrics for corporate goods vehicle operators in Great Britain, including the number authorised for at least 100 vehicles.

## Coverage

Berway snapshot dated 2026-12-21, based on DVSA records loaded on 2026-12-18.

The release contains 3 rows in each format. The CSV uses UTF-8 with a byte-order mark. The JSON is an array of records with the same fields and values.

## Method

- Include limited companies and limited liability partnerships with a valid Standard National or Standard International goods vehicle licence and a qualifying company registration number.
- Count each licence number once and sum its authorised vehicles by company registration number. Apply the 100-vehicle threshold to each operator’s combined limit.

- `corporate_operators` — Corporate operators
- `authorised_vehicles` — Vehicles authorised across the sample
- `operators_at_least_100` — Operators authorised for at least 100 vehicles

## Limitations

These limits describe permitted capacity. They do not measure vehicles owned, vehicles in service or capacity available for hire. Sole traders, restricted licences and passenger services are outside the sample. Great Britain covers England, Scotland and Wales. The files contain three aggregate indicators, with no operator-level rows or identifiers.

## License and attribution

Source: Traffic Commissioners and Driver and Vehicle Standards Agency (DVSA), Vehicle Operator Licensing records. Contains public sector information licensed under the Open Government Licence v3.0. Berway filtered, deduplicated and aggregated the source records.

[UK Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) · [Traffic Commissioners · DVSA operator licence records](https://www.data.gov.uk/dataset/2a67d1ee-8f1b-43a3-8bc6-e8772d162a3c/traffic-commissioners-goods-and-public-service-vehicle-operator-licence-records)

## Berway

- [Canonical study](https://berway.co/en/research/great-britain-goods-operators)
- [Public Berway MCP](https://berway.co/mcp)
- Contact <aleksandr@berway.co>
