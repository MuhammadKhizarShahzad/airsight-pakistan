# AirSight Pakistan — Air Quality Monitoring & Forecasting Prototype

An environmental data science and machine learning prototype investigating particulate matter ($\text{PM}_{2.5}$, $\text{PM}_{10}$), nitrogen dioxide ($\text{NO}_2$), and surface meteorological dynamics across **Lahore**, **Gujranwala**, and **Faisalabad** in Punjab, Pakistan.

## Project Components

1. **Machine Learning Forecasting Experiment (This Repository):**
   - **Notebook:** [`ml-experiment/airsight_pakistan_pm25_forecasting.ipynb`](ml-experiment/airsight_pakistan_pm25_forecasting.ipynb) (executable directly via Google Colab).
   - **Scope:** Collects multi-day hourly Open-Meteo air quality and weather data across all three cities, engineers lag, rolling, and cyclical time features, and evaluates 24-hour ahead $\text{PM}_{2.5}$ predictions across **Random Forest**, **XGBoost**, and **LightGBM** against a **24-hour persistence baseline** using a strict chronological 80/20 split (`MAE`, `RMSE`, $R^2$).
2. **Interactive Monitoring & Research Dashboard (Companion Repository):**
   - **Repository:** [MuhammadKhizarShahzad/airsight-pakistan-dashboard](https://github.com/MuhammadKhizarShahzad/airsight-pakistan-dashboard)
   - **Scope:** Full-stack React, TypeScript, and Node.js/Express application featuring real-time Open-Meteo CAMS data, US EPA (2024 Revised) AQI sub-index validation, historical reanalysis trends, external 24–72 hour atmospheric forecasts, interactive spatial mapping, Pearson correlation analysis, and research methodology documentation.

## Key Scientific & Methodological Findings

- **Observed vs. Modeled Data:** Air quality series rely on Open-Meteo / ECMWF CAMS atmospheric composition grids (~40 km resolution) rather than calibrated ground reference monitors (FEM/FRM). Short-term dashboard forecasts are clearly labeled as external atmospheric model projections rather than custom ML outputs.
- **ML Benchmark Result:** On the chronological test split, the 24-hour persistence baseline ($\text{MAE} = 40.97$, $\text{RMSE} = 58.88$, $R^2 = 0.5707$) outperformed default tree ensembles (`Random Forest`, `XGBoost`, `LightGBM`), reflecting seasonal shifts into higher winter smog regimes and tree-model extrapolation limits beyond training target ranges.
- **Correlation vs. Causation:** Exploratory meteorological correlations capture linear co-variation rather than direct physical causation.

## Author

- **Muhammad Khizar Shahzad**
