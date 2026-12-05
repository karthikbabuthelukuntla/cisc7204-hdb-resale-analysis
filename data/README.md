# Datasets

The three CSV files below are the **full source copies** supplied with the project. Cleaning is performed in the final notebook and does not overwrite these files.

## 1. `ResaleflatpricesbasedonregistrationdatefromJan2017onwards.csv`

- **Rows × columns:** 244,005 × 11
- **Coverage:** 2017-01 to 2026-11
- **Description:** One row per recorded HDB resale transaction, including month, town, flat type, block/street, storey range, floor area, flat model, lease commencement, remaining lease and resale price. This is the primary source for RQ1–RQ5.
- **Source:** https://data.gov.sg/datasets?formats=csv&resultId=d_8b84c4ee58e3cfc0ece0d773c8ca6abc

## 2. `HDBPropertyInformation.csv`

- **Rows × columns:** 13,392 × 24
- **Description:** Building-level HDB property attributes such as block, street, maximum floor, completion year, property-use flags, contract-town code and dwelling-unit counts. It is profiled as supplementary context and is not used to claim a transaction-level causal model.
- **Source:** https://developers.data.gov.sg/datasets?resultId=d_17f5382f26140b1fdae0ba2ef6239d2f&topics=housing

## 3. `HDBResalePriceIndex1Q2009100Quarterly.csv`

- **Rows × columns:** 147 × 2
- **Coverage:** 1990-Q1 to 2026-Q3
- **Description:** Official quarterly HDB Resale Price Index with 2009 Q1 = 100. It supplies long-run context for the transaction-derived RQ5 trends.
- **Source:** https://data.gov.sg/datasets/d_14f63e595975691e7c24a27ae4c07c79/view

## Data quality snapshot

| Dataset | Missing cells | Exact duplicate rows |
|---|---:|---:|
| Resale transactions | 0 | 318 |
| Property information | 0 | 0 |
| Resale price index | 0 | 0 |

`checksums.sha256` records SHA-256 hashes for integrity verification. Field-level definitions are in `../CODEBOOK.md`.
