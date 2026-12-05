# Final Project Report

## HDB Resale Flat Prices in Singapore

**CISC7204 — Class C, Team 03 (YOLO)**  
**Analysis period:** source data through November 2026; RQ5 trend endpoint September 2026

## Abstract

This project examines how town, flat type, floor area, remaining lease and time relate to Singapore HDB resale prices. It analyses 244,005 raw transaction records from January 2017 to November 2026, supplemented by HDB property information and the official quarterly resale price index. Exact duplicates are removed, unit price and numeric lease are derived, and grouped medians, correlation, distribution plots and rolling time-series summaries are used. The results show substantial town differences, an ordered total-price gradient by flat type, a very weak within-4-room area–price linear association, non-monotonic lease-band differences, and broad nominal unit-price growth after 2020. These findings are descriptive and should not be interpreted as causal effects.

## 1. Research questions

1. **RQ1:** Do HDB resale prices differ across towns in Singapore?
2. **RQ2:** How does flat type relate to HDB resale prices?
3. **RQ3:** What is the relationship between floor area and total resale price?
4. **RQ4:** How does remaining lease relate to HDB resale unit prices?
5. **RQ5:** How have HDB resale unit prices changed over time for different flat types?

## 2. Data and methods

The primary source is the official transaction-level HDB resale price dataset. The submitted copy contains 244,005 rows and 11 fields. The property dataset contains 13,392 rows and the quarterly index contains 147 observations. Source links and complete field definitions are provided in `data/README.md` and `CODEBOOK.md`.

The notebook removes 318 exact duplicate transaction rows, parses dates and lease, checks required values and computes price per square metre. RQ1–RQ4 use the two complete years 2024–2025 (52,888 rows). RQ1, RQ3 and RQ4 focus on 22,817 4-room transactions. RQ5 uses monthly median unit prices from January 2017 through September 2026 and a three-month rolling mean.

Medians are preferred to means for price comparisons because transaction prices are skewed. Towns/flat types with fewer than 100 transactions and lease bands with fewer than 30 are excluded from their respective displays. Extreme but valid-looking observations are not removed merely for being extreme.

## 3. Findings

### RQ1 — Town differences

![Ranked town median unit prices](visuals/RQ1_town_median_price_per_sqm.png)

Central Area records the highest displayed 4-room median at **SGD 12,021/sqm** (n = 135), while Choa Chu Kang records the lowest at **SGD 5,351/sqm** (n = 1135). The ratio is approximately **2.25×**. The evidence supports an association between town and unit price, but it does not isolate location from lease, flat attributes or other neighbourhood characteristics.

### RQ2 — Flat-type total prices

![Flat-type median total prices](visuals/RQ2_flat_type_median_resale_price.png)

Median total prices are **SGD 875,000** for Executive, **SGD 712,000** for 5-room, **SGD 610,000** for 4-room, **SGD 430,000** for 3-room and **SGD 355,000** for 2-room flats. The ordered gradient answers a total-price question. Unit-price medians are separately available in `results/rq2_flat_type_summary.csv` and should not be confused with this chart.

### RQ3 — Floor area and total price

![Floor area versus total resale price](visuals/RQ3_floor_area_vs_resale_price.png)

Across all 22,817 4-room observations, the Pearson correlation is **r = -0.056**. This very weak negative linear association and the wide spread around the fitted line indicate that floor area alone explains little of the observed total-price variation. The displayed scatter and fitted line use a fixed random sample of up to 8,000 observations for legibility; the coefficient uses the full sample.

### RQ4 — Remaining lease

![Lease-band median unit prices](visuals/RQ4_lease_median_price_per_sqm.png)

The **80–89 years** band has the highest median at **SGD 7,391/sqm**. Lower medians occur in some shorter-lease bands, but the ordering is not strictly monotonic. The under-50 band, for example, is above some longer-lease groups. This warns against interpreting the descriptive bars as a pure lease-decay curve.

![Lease-band unit-price distributions](visuals/RQ4_lease_price_distribution.png)

The boxplot adds distributional context: unit prices vary substantially and overlap across lease bands. Outlier points are not drawn for readability, but no observations are removed from the box or median calculations.

### RQ5 — Trends by flat type

![Three-month rolling unit-price trends](visuals/RQ5_flat_type_price_trends.png)

All five major flat types end above their 2017 levels. The change between median unit prices in 2017 and January–September 2026 ranges from approximately **43% to 56%** across these categories. Growth becomes more pronounced after 2020, and 2-room flats occupy the highest unit-price band late in the period. These nominal medians are affected by changing transaction composition and are not a constant-quality index.

### Official index context

![Official HDB Resale Price Index](visuals/Context_resale_price_index.png)

The official index reaches **202.5 in 2026-Q3**. Its long history shows earlier cycles and a relatively flat mid-2010s phase before the strong post-2020 increase. This supports the broad timing seen in RQ5, although the index and unadjusted transaction medians are methodologically different.

## 4. Visual design and storytelling

Every figure is paired with a Markdown cell in the final notebook that explicitly answers:

1. How the visual follows effective-design guidelines associated with Alberto Cairo.
2. Whether it is truthful and which visible features support that judgement.
3. Whether it is functional and how it helps the reader complete a comparison or interpretation task.
4. Whether it is beautiful in the sense of clear hierarchy, legibility and restraint.
5. Whether it is insightful and what defensible pattern or qualification it reveals.

Common practices include zero-based bar charts, continuous time axes, explicit units and filters, source captions, direct value labels where useful, disclosed sampling/smoothing, accessible contrast and avoidance of 3D decoration.

## 5. Limitations

- Observational associations do not identify causation.
- The analysis does not jointly control for town, lease, storey, model, transport access, schools, amenities, renovation or condition.
- Nominal SGD values are not inflation-adjusted; median time trends vary with transaction composition.
- Group thresholds improve stability but omit small groups.
- RQ3 separates the full-sample coefficient from the disclosed display sample used for points and the fitted line.
- Only exact duplicate rows are removed; no official unique transaction identifier is available in the submitted workflow for broader deduplication.
- HDB Property Information is not reliably joined to transactions and therefore remains supplementary.
- RQ5 ends in September 2026 by design; later 2026 months are not treated as a complete-period trend endpoint.

## 6. Conclusion

The project provides a reproducible descriptive account of Singapore HDB resale prices. Location and flat type show clear group differences, while within-4-room floor area alone is a weak linear predictor of total price. Lease bands show non-monotonic medians and overlapping distributions, demonstrating the need to consider group composition. Time-series plots show broad nominal growth after 2020. The most defensible next step is a multivariable hedonic model with appropriate uncertainty estimates and richer location/property controls.

## References

1. Government Technology Agency of Singapore. Data.gov.sg — HDB Resale Flat Prices. https://data.gov.sg/datasets?formats=csv&resultId=d_8b84c4ee58e3cfc0ece0d773c8ca6abc
2. Government Technology Agency of Singapore. Data.gov.sg — HDB Property Information. https://developers.data.gov.sg/datasets?resultId=d_17f5382f26140b1fdae0ba2ef6239d2f&topics=housing
3. Government Technology Agency of Singapore. Data.gov.sg — HDB Resale Price Index (1Q2009 = 100), Quarterly. https://data.gov.sg/datasets/d_14f63e595975691e7c24a27ae4c07c79/view
4. Cairo, A. *The Truthful Art: Data, Charts, and Maps for Communication*. New Riders.
5. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly Media.
6. Wilke, C. O. (2019). *Fundamentals of Data Visualization*. O'Reilly Media.
