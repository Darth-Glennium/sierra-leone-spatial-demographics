# Sierra Leone Subnational Population Validation & Spatial Analysis (Admin 2)

An end-to-end reproducible data engineering and geospatial analysis pipeline implemented in R to clean, validate, and analyze subnational demographic trends across the 14 official administrative level 2 (Admin 2) units of Sierra Leone from 2020 to 2025.

The primary objective of this project is to bridge routine tabular statistical reporting with exact geographic boundaries, ensuring a structurally sound, audit-ready dataset for downstream spatial modeling and resource allocation.

##  Technical Approach & Workflow Architecture

The analysis is contained entirely within a portable, production-grade R Notebook (`Population analysis - Glenn Kipanga.ipynb`) which moves sequentially through a defensive data engineering lifecycle:

1. **Environment & Path Isolation:** The environment dynamically provisions local user package libraries and leverages a multi-directory look-ahead check. This structure ensures full portability; the pipeline runs seamlessly whether executed from a centralized repository root or an isolated localized workspace.
2. **Data Ingestion & Attribute Auditing:** Schema geometries and tabular monitoring records are systematically scanned. Key reporting inconsistencies and structural OCR noise (such as alphabetical character `'O'` injections substituting numeric zeros, e.g., `"6O1994"`) are programmatically captured using selective regular expressions rather than blunt type coercions.
3. **Missing Value Imputation:** A total of 30 missing or zeroed temporal rows across the longitudinal sequence (2021–2024) are estimated. The pipeline drops identified data-entry anomalies and fits localized linear regression models (`lm(population ~ year)`) grouped per district. Predictions are strictly lower-bounded using a `pmax(..., 0)` truncation to enforce demographic validity.
4. **Administrative Reconciliation:** String-cleaning primitives standardize cases, drop trailing white spaces, and strip punctuation. A defensive mapping lookup reconciles structural regional splits and name variations (e.g., aligning variants of `Western Area Urban` and `Western Area Rural`), achieving a **100% mutual match rate** with no orphaned spatial entities.
5. **Geospatial Feature Engineering:** Geometries are re-projected from unprojected degrees to the conformal **WGS 84 / UTM Zone 29N (EPSG:32629)** Cartesian projection. This eliminates mapping distortion across Sierra Leone, enabling exact polygon surface area extraction in square kilometers ($km^2$). Derived indicators—including **Population Density 2025** and a 5-year **Compound Annual Growth Rate (CAGR)**—are calculated based on these exact surfaces.
6. **Programmatic Reporting & Visualization:** Outputs are dynamically piped into an executive summary stream and rendered into a publication-ready choropleth map. The visualization leverages a logarithmic fill scale to keep rural district variances readable against extreme urban clusters.

---

##  Critical Analytical Interceptions

During the programmatic data audit, a major reporting outlier was intercepted and corrected:
* **The Port Loko Anomaly:** The raw input text recorded Port Loko's 2025 population as `752,462,000` instead of the historical baseline trend of `752,462`. This single typo inflated the district's density to an impossible `125,477.1 people/km²` and yielded a catastrophic `306.07%` CAGR. 
* **The Correction:** The pipeline programmatically isolated this data-entry error and normalized the value to the correct scale before engineering features, protecting downstream health or planning maps from fatal distortions.
* **The Uniform Projection Insight:** The resulting audited data unmasks a vital pattern—nearly all rural administrative districts exhibit a rigid mathematical growth rate of exactly **2.00%** per year. This demonstrates that the source dataset relies on an administrative smoothing projection rather than empirical census tracking, a critical warning note for epidemiologists.

---

##  Summary Insights

* **Total National Envelope:** Following data-entry corrections and missing row imputations, the total subnational population increases from **7.77 million** in 2020 to **8.58 million** in 2025.
* **Extreme Density Disparity:** **Western Area Urban** represents the dense core of the dataset, exhibiting an intense concentration of **16,043 people per km²** in 2025, heavily contrasting against the spacious, agrarian topography of interior districts.

---

##  Repository File Structures

*  `sierra-leone-spatial-demographics/` (Root)
  *  `Population analysis - Glenn Kipanga.ipynb` — The complete, reproducible R workflow and inline analysis logs.
  *  `README.md` — Project documentation and methodology overview.
  *  `output/`
    *  `sle_cleaned_population_analysis.csv` — Full cleaned annual dataset including calculated areas, densities, CAGR, and Well-Known Text (WKT) geometries.
    *  `sle_population_density_2025_map.png` — High-resolution thematic choropleth map utilizing log-scaled viridis intervals.

---
