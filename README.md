# Space Weather & Satellite Solar Array Telemetry Analytics

Predictive modeling and geomagnetic storm impact analysis on CubeSat solar array telemetry (May 2024, including the May 10–11 Gannon superstorm).

## Repository Contents
- `Space_Weather_Satellite_Power_Analysis.ipynb` — Complete, executable end-to-end analysis notebook.
- `Space_Weather_Satellite_Power_Presentation.pptx` — 11-slide final presentation with visual results and Technical Decision Log.
- `requirements.txt` — Python dependencies.

## Datasets (place in the repository root before running)
- `RAW_Satellite_Power_Panel1_Panel2_May2024.csv` (1-minute solar panel telemetry; 38,876 rows)
- `All_spaceweather_5M.xlsx` (`goess_part_flux_P5M` sheet; 5-minute space weather; 8,641 rows)

## Key Results
- **Data Integration:** Downsampled 1-min power to 5-min bins and merged with space weather (`7,773` rows, `99.96%` complete) after removing 1 boot transient and 2 dead electron channels (`E_8`, `E4_0`).
- **Predictive Modeling (80/20 Temporal Split):**
  - Baseline (Orbit-phase climatology): `RMSE = 0.1674 W`, `MAE = 0.0912 W`, `R² = 0.9940`
  - Linear Regression: `RMSE = 0.0997 W`, `MAE = 0.0589 W`, `R² = 0.9979`
  - Random Forest: `RMSE = 0.1005 W`, `MAE = 0.0577 W`, `R² = 0.9978`
  - XGBoost: `RMSE = 0.1050 W`, `MAE = 0.0640 W`, `R² = 0.9976`
- **5-Fold `TimeSeriesSplit` Validation:** Random Forest (`mean |err| = 0.0592 W`) significantly outperforms XGBoost (`0.0691 W`) and Linear Regression (`0.1108 W`) ($p \ll 0.001$).
- **Bonus Challenge:** After removing the 90-min orbital signal, May 2024 geomagnetic storms showed no statistically or practically significant short-term impact on solar power (`p = 0.414`, `0.064%` difference, Panel 1 vs. Panel 2 $r = -0.0114$).

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Space_Weather_Satellite_Power_Analysis.ipynb
```
