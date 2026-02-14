# Retail Demand Forecasting

Build and compare multiple forecasting models to predict retail demand and optimize inventory, staffing, and operations.

## Overview

This project implements a comprehensive demand forecasting system for retail businesses. It compares multiple forecasting approaches including classical time series models (SARIMA, Moving Average) and modern methods (Prophet, LSTM) to help businesses make better inventory and operational decisions.

## Business Problem

Retail companies need accurate demand forecasts to:
- **Optimize inventory** - Avoid overstock and stockouts
- **Plan staffing** - Ensure adequate staff during peak periods
- **Manage operations** - Prepare for demand fluctuations
- **Reduce costs** - Minimize inventory holding costs and lost sales

## Features

- **Multiple Forecasting Models**:
  - Naive Baseline
  - Moving Average
  - SARIMA (Seasonal ARIMA)
  - Prophet (Facebook's forecasting tool)
  - LSTM (Deep Learning)

- **Comprehensive Evaluation**:
  - MAE (Mean Absolute Error)
  - RMSE (Root Mean Squared Error)
  - MAPE (Mean Absolute Percentage Error)
  - Business cost analysis

- **Pattern Analysis**:
  - Trend detection
  - Weekly/monthly seasonality
  - Anomaly detection
  - Business event correlation

## Dataset

- **Source**: UCI Online Retail II Dataset
- **Format**: Excel file (`online_retail_II.xlsx`)
- **Size**: ~45MB (excluded from git)
- **Content**: Real transaction-level data from UK-based online retailer
- **Download**: Available from UCI Machine Learning Repository

## Technologies

- **Python 3.x**
- **pandas, numpy** - Data manipulation
- **matplotlib, seaborn** - Visualization
- **statsmodels** - SARIMA model
- **prophet** - Facebook Prophet
- **tensorflow/keras** - LSTM neural network
- **scikit-learn** - Evaluation metrics

## Installation

```bash
pip install pandas numpy matplotlib seaborn statsmodels prophet tensorflow scikit-learn openpyxl
```

**Note**: For Prophet, you may need:
```bash
pip install prophet
# Or if that fails:
pip install fbprophet
```

## Usage

1. Download the dataset:
   - Get `online_retail_II.xlsx` from UCI repository
   - Place it in the project directory (or update the path in the notebook)

2. Run the notebook cells in order:
   - Data loading and preprocessing
   - Exploratory data analysis
   - Model building and training
   - Model comparison and evaluation
   - Business cost analysis

3. Results include:
   - Forecast accuracy metrics for each model
   - Visualizations of forecasts vs actuals
   - Model comparison summary
   - Business cost implications

## Project Structure

```
Retail_Forecasting_Project/
├── Retail_Demand_Forecasting.ipynb  # Main notebook
├── README.md                        # This file
├── .gitignore                       # Git ignore rules
└── online_retail_II.xlsx            # Dataset (download separately, not in repo)
```

## Model Comparison

The project compares models on:
- **Accuracy**: MAE, RMSE, MAPE metrics
- **Interpretability**: How easy to understand and explain
- **Robustness**: Handling of anomalies and outliers
- **Productionization**: Ease of deployment and maintenance

## Key Insights

- **Classical models** (SARIMA, Moving Average) are interpretable and work well for stable patterns
- **Prophet** handles seasonality and holidays automatically
- **LSTM** can capture complex patterns but requires more data and tuning
- **Business costs** help translate forecast errors into actionable insights

## Notes

- The dataset (`online_retail_II.xlsx`) is not included in this repository due to size (~45MB)
- Download it separately from the UCI repository
- Models are trained on historical data and evaluated on test sets
- Results may vary based on data preprocessing choices

## License

[Your License Here]
