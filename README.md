# PM2.5 Forecasting in Hanoi, Vietnam

## Project Overview

This project investigates historical PM2.5 concentration patterns in Hanoi, Vietnam, and compares statistical and machine learning models for daily PM2.5 forecasting.

The study evaluates ten forecasting configurations, including traditional time-series methods and machine learning approaches.

## Research Questions

1. What historical trends and temporal patterns characterize PM2.5 concentrations?
2. What monthly and weekly patterns can be observed?
3. How accurately can statistical time-series models forecast PM2.5?
4. Can machine learning methods improve forecasting accuracy?
5. Do additional air-quality and environmental variables improve forecasting performance?

## Models

- Naive Forecast
- ARIMA
- SARIMA
- Holt-Winters / ETS
- Random Forest
- XGBoost
- ARIMAX
- SARIMAX
- Random Forest with additional predictors
- XGBoost with additional predictors

## Dataset

The project uses the Hanoi Air Quality Dataset, covering August 1, 2022 to February 18, 2026.

Source: [Zenodo Dataset](https://doi.org/10.5281/zenodo.18673906)

The target variable is PM2.5, measured in µg/m³.

## Installation

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Ensure `air_quality_historical.csv` is in the same folder as the notebook.
3. Open `forecast_pm25.ipynb` in Jupyter Notebook or JupyterLab.
4. Restart the kernel and run all cells.

The notebook generates forecasting results, evaluation metrics, and visualizations.

## Evaluation

The models are evaluated using a chronological training/testing split and rolling one-step-ahead forecasting.

The primary metrics are:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Main Findings

ARIMAX achieved the best overall recorded forecasting performance, with an RMSE of 16.24 and an MAE of 12.52.

XGBoost was the strongest model using PM2.5 historical values alone, achieving an RMSE of 16.52.

The findings suggest that additional predictors can improve forecasting performance, but their contribution depends on the model.

## Limitations

- The dataset is model-derived rather than direct monitoring-station data.
- The daily aggregation procedure is undocumented.
- Only one chronological test period is used.
- Model hyperparameters were not exhaustively optimized.

## Author

[Your Name]

Faculty of Data Science and Artificial Intelligence  
National Economics University
