# Codebook and Data Preparation Guide

## Measures and conventions

- Monetary values are nominal **Singapore dollars (SGD)**.
- Floor area is measured in **square metres (sqm)**.
- `price_per_sqm = resale_price / floor_area_sqm`.
- A month such as `2017-01` is parsed as the first day of that month for date handling; it still represents the transaction month.
- Remaining lease is converted to decimal years: years + months / 12.
- RQ1–RQ4 use 2024–2025; RQ1/RQ3/RQ4 restrict to `4 ROOM`; RQ5 uses five major flat types through September 2026.

## Resale transaction fields — `ResaleflatpricesbasedonregistrationdatefromJan2017onwards.csv`

| Field | Type in raw CSV | Meaning / use |
|---|---|---|
| `month` | text (`YYYY-MM`) | Resale transaction registration month; converted to datetime |
| `town` | text | HDB town/planning-area label; grouping field for RQ1 |
| `flat_type` | text | Flat category such as 2 ROOM, 3 ROOM, 4 ROOM, 5 ROOM or EXECUTIVE |
| `block` | text | HDB block identifier as supplied |
| `street_name` | text | Street name as supplied |
| `storey_range` | text | Reported storey band of the transacted flat |
| `floor_area_sqm` | numeric | Flat floor area in square metres |
| `flat_model` | text | HDB flat-model label as supplied |
| `lease_commence_date` | integer | Year in which the original lease commenced |
| `remaining_lease` | text | Remaining lease expressed as years and optional months |
| `resale_price` | numeric | Total recorded resale transaction price in SGD |

## HDB property fields — `HDBPropertyInformation.csv`

| Field | Meaning / use |
|---|---|
| `blk_no` | Block number as supplied |
| `street` | Street name as supplied |
| `max_floor_lvl` | Maximum building floor level |
| `year_completed` | Building completion year |
| `residential` | Residential-use indicator (`Y`/`N`) |
| `commercial` | Commercial-use indicator (`Y`/`N`) |
| `market_hawker` | Market/hawker facility indicator (`Y`/`N`) |
| `miscellaneous` | Miscellaneous-use indicator (`Y`/`N`) |
| `multistorey_carpark` | Multi-storey carpark indicator (`Y`/`N`) |
| `precinct_pavilion` | Precinct pavilion indicator (`Y`/`N`) |
| `bldg_contract_town` | Building contract-town code as supplied |
| `total_dwelling_units` | Total dwelling units recorded for the property |
| `1room_sold` | Number of sold 1-room units |
| `2room_sold` | Number of sold 2-room units |
| `3room_sold` | Number of sold 3-room units |
| `4room_sold` | Number of sold 4-room units |
| `5room_sold` | Number of sold 5-room units |
| `exec_sold` | Number of sold Executive units |
| `multigen_sold` | Number of sold multi-generation units |
| `studio_apartment_sold` | Number of sold studio-apartment units |
| `1room_rental` | Number of rental 1-room units |
| `2room_rental` | Number of rental 2-room units |
| `3room_rental` | Number of rental 3-room units |
| `other_room_rental` | Number of other rental units |

## Resale price index fields — `HDBResalePriceIndex1Q2009100Quarterly.csv`

| Field | Type | Meaning / use |
|---|---|---|
| `quarter` | text (`YYYY-Qn`) | Calendar quarter; converted to a quarterly timestamp |
| `index` | numeric | Official HDB Resale Price Index, 2009 Q1 = 100 |

## Derived fields

| Field | Definition | Used in |
|---|---|---|
| `remaining_lease_years` | Parsed years + parsed months / 12 | RQ4 lease bands |
| `price_per_sqm` | `resale_price / floor_area_sqm` | RQ1, RQ4, RQ5; also exported for RQ2 |
| `year` | Calendar year extracted from `month` | Period filters |
| `lease_group` | `[0,50)`, `[50,60)`, `[60,70)`, `[70,80)`, `[80,90)`, `[90,101)` years | RQ4 |
| `date` | Quarterly timestamp derived from `quarter` | Supplementary index chart |

## Cleaning and inclusion rules

1. Remove **318** exact duplicate resale rows; raw row count 244,005 becomes 243,687.
2. Coerce area, price and lease-commencement year to numeric values; parse month and remaining lease.
3. Drop rows missing core analysis fields or with non-positive area/price. No such additional loss is hidden: assertions in the notebook validate core fields.
4. Do not delete observations solely for extreme prices or areas. Use medians and show distribution context.
5. RQ1: 4-room, 2024–2025, towns with at least 100 transactions.
6. RQ2: all flat types in 2024–2025 with at least 100 transactions; chart shows total price, table also contains unit price.
7. RQ3: 4-room, 2024–2025; correlation uses all 22,817 rows, scatter/fitted line use a fixed random sample of at most 8,000.
8. RQ4: 4-room, 2024–2025, lease groups with at least 30 transactions. Boxplot outlier points are not drawn, but records are not removed from box/median calculations.
9. RQ5: monthly medians by flat type, followed by a three-month rolling mean with three non-missing months required.

## Result tables

| File | Description |
|---|---|
| `results/data_quality_summary.csv` | Dimensions, missing cells and exact duplicates for all three sources |
| `results/rq1_town_summary.csv` | Town median unit price and transaction count |
| `results/rq2_flat_type_summary.csv` | Flat-type total/unit medians and counts |
| `results/rq3_correlation.csv` | Full/display sample sizes and Pearson coefficient |
| `results/rq4_lease_summary.csv` | Lease-band median unit prices and counts |
| `results/rq5_monthly_flat_type_price_per_sqm.csv` | Monthly median unit prices by flat type |
| `results/rq5_monthly_flat_type_price_per_sqm_3m_rolling.csv` | Three-month rolling means in wide format |
| `results/run_manifest.json` | Successful-run status, row counts and generated-file list |
