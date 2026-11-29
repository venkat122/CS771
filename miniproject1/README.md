# Mini-Project 1: Next-Day PM2.5 Forecasting and Heatmap Generation

- **Course:** CS771 (Autumn 2026), IIT Kanpur
- **Problem Statement:** [`mini-project-1.pdf`](mini-project-1.pdf)
- **Final Report:** [`report.pdf`](report.pdf)
- **Notebooks:**
  - [`part0_kanpur_cleaning.ipynb`](part0_kanpur_cleaning.ipynb) — Part 0: Raw sensor dataset sanitization (Kanpur)
  - [`CS771_MP1_Parts1to5.ipynb`](CS771_MP1_Parts1to5.ipynb) — Parts 1–5: Forecasting, feature engineering, lead-time study, and spatial heatmaps (Bihar)

---

## Overview

This project tackles two core air-quality modeling tasks using low-cost PM2.5 sensor networks without neural networks or external weather/satellite data:

1. **Part 0 — Raw Sensor Data Cleaning (Kanpur, 76 sensors, Jul–Aug 2026):**
   - Reshaped 15-minute UTC wide data into a full `sensor_id × timestamp_utc` hourly grid (`113,088` rows).
   - Diagnosed and flagged anomalies without silent deletion: `error_code` (`999`), implausible `zero`s, `partial_invalid` hours, `stuck` sensors (`>= 24` consecutive identical readings), `spike`s (`> 500 µg/m³` and `> 5×` network median), `dropped_sensor` (`> 50%` flagged), and network `outage`s (`< 10%` reporting).
   - Evaluated inter-device calibration between 10-digit and 8-char sensor families across 21 co-located pairs (`< 3 km`) using offset, ratio, OLS, Deming, and quantile mapping.

2. **Parts 1–5 — 24-Hour-Ahead PM2.5 Forecasting & Heatmaps (Bihar, 468 stations, Jan–Nov 2024):**
   - Strict temporal split with zero data leakage: **Train** (`1 Jan – 31 Aug`), **Validation** (`1 Sep – 30 Nov`, `42,588` targets), **Hidden Test** (`1 – 30 Dec`).
   - Engineered **53 features across 5 groups**:
     - **G1 (33):** Same-day 24h profile (24 lags, morning clearing slope, night accumulation, summary stats).
     - **G2 (4):** Multi-day history (weekly noon lags, 3h-noon denoised, 14-day station-vs-Bihar offset).
     - **G3 (4):** Local spatial neighbourhood (12-NN means, `< 25 km` inner ring, NW upwind quadrant).
     - **G4 (7):** State-wide spatial context (7-day affinity ratio, spatial PCA scores, plume-centroid drift, seasonal cosine).
     - **G5 (5):** Regional & behavioural K-means clusters (`K = 18` geographic, `K = 6` diurnal cycle).
   - Built a non-neural ensemble blend: **`0.50 × Ridge(α = 10000) + 0.25 × Nyström RBF Kernel Ridge(α = 10000) + 0.25 × Persistence`**.
   - Generated 0.05° (`3,396` grid points) spatial PM2.5 heatmaps across Bihar and analyzed forecast accuracy across multiple lead times.

---

## Validation Results (Sep–Nov 2024, 468 Stations)

| Model | Val RMSE (µg/m³) | Val MAE (µg/m³) | Nov RMSE (µg/m³) |
| :--- | :---: | :---: | :---: |
| **Persistence Baseline** | 32.75 | 17.47 | 47.81 |
| **Part 1 Fixed Ridge Baseline** | 29.58 | 18.16 | 43.06 |
| **Random Forest (200 trees)** | 32.24 | 18.25 | 48.78 |
| **Gradient-Boosted Trees (HGBR)** | 32.47 | 18.37 | 49.43 |
| **Ridge (α = 10000, 53 features)** | 28.33 | 16.20 | 41.55 |
| **Final Blend (Ridge + RBF + Persistence)** | **28.02** | **15.85** | **41.10** |
