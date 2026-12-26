# Sales & Demand Forecasting (Future Interns - Task 1)

**Intern:** Harini Palani  
**Internship:** Future Interns Machine Learning Internship  
**CIN:** FIT/DEC26/ML11483  

## Overview
Built an end-to-end time-series sales forecasting pipeline using historical retail data (`mock_kaggle.csv`) in Google Colab to predict daily sales demand (`venda`).

## Repository Structure
- `data/`: Dataset files (`mock_kaggle.csv`)
- `notebooks/`: Colab notebook (`task1_forecast.ipynb`)
- `outputs/`: Generated forecast and residual plots (`forecast_vs_actual.png`, `residuals.png`)

## Data & Feature Engineering
- **Columns used:** `data` (date), `venda` (sales/units), `estoque` (stock), `preco` (price)
- **Cleaning:** Parsed dates, sorted chronologically, removed duplicates, filtered negative sales, and handled missing values via time interpolation and forward/backward fill.
- **Features:**
  - Calendar attributes: `day_of_week`, `month`, `year`, `is_weekend`
  - Lag features: `lag_1`, `lag_7`, `lag_14`
  - Shifted rolling means: `roll_7`, `roll_14`

## Model & Evaluation
- **Model:** Ridge Regression (`alpha=1.0`)
- **Validation Strategy:** Chronological train/test split (last 30 days held out for testing)
- **Test Set Metrics:**
  - **MAE:** 52.97
  - **RMSE:** 71.22
  - **MAPE:** 48.56%

## Key Takeaways
- The baseline Ridge model effectively captures the overall July 2016 demand level and medium-term trends.
- Residuals are centered around zero with no strong drift, though sharp single-day spikes and troughs lead to larger localized errors (up to roughly +/- 150 units).

## Outputs
![Sales Forecast vs Actual](outputs/forecaste_vs_actual.png)
![Forecast Residuals](outputs/residuals.png)
