# Seoul Bike Demand Prediction

Predicting the number of bikes rented each hour in Seoul's public bike-sharing system, and explaining what drives the predictions.

**M1 MIAGE 2IS · Université Toulouse Capitole · Data Analysis & Visualisation (2026)**
**Team:** Ali ALHAJ · Talha FAKHAR · Hanane Elouchefoune

## Results

| Model | Test R² | Test MAE (bikes/hour) |
|---|---|---|
| **Linear Regression (final)** | **0.941** | **79** |
| XGBoost | 0.926 | 78 |
| Persistence baseline ("next hour = this hour") | 0.614 | 199 |

The final model cuts the naive forecast's error by about 60 %, on five weeks of data never used for training or model selection (23 Oct – 30 Nov 2018).

## Approach

1. **Exploratory analysis:** daily commuting vs leisure patterns, seasonality, non-linear weather effects, interactive Plotly charts.
2. **Data cleaning without imputation:** duplicates removed, 17 impossible humidity values recomputed with the Magnus formula, 295 service-closure hours set aside (rule: closed → 0 bikes).
3. **Features from the EDA:** working-day flag, hour × day type, and the rentals of the previous hour and of the same hour the day before.
4. **Time-aware evaluation:** chronological 80/10/10 split and 5-fold time-series cross-validation, to avoid data leakage.
5. **Models:** baselines, Linear Regression, Random Forest and XGBoost, with randomized hyperparameter search.
6. **Explainable AI:** regression coefficients, permutation importance, SHAP and counterfactual explanations (DiCE).

**Key insight:** recent demand and the daily rhythm drive the forecast; the weather only fine-tunes it. With well-designed features, a simple interpretable model matches XGBoost.

## Repository structure

```
├── notebooks/       Seoul_Bike_Demand_final.ipynb (full analysis, with outputs)
├── data/            SeoulBikeData.csv
├── presentation/    Project slides
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Seoul_Bike_Demand_final.ipynb
```

The notebook was developed in Google Colab. Make sure the path in the data-loading cell points to `data/SeoulBikeData.csv`.

## Dataset

Seoul Bike Sharing Demand, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand
One year of hourly data (Dec 2017 – Nov 2018): rentals, weather, season, holidays and service status.

Sathishkumar V E & Cho, Y. (2020). A rule-based model for Seoul Bike sharing demand prediction using weather data. *European Journal of Remote Sensing*, 53(sup1), 166–183.
