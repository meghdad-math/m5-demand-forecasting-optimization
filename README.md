# M5 Demand Forecasting and Inventory Optimization

## Project Overview

This project investigates demand forecasting and inventory optimization using historical retail sales data from the M5 Forecasting Accuracy competition.

The goal is to develop and evaluate forecasting methods for intermittent demand and explore how forecast uncertainty can support inventory decision-making.

The project combines statistical time series analysis, forecasting model evaluation, and inventory optimization under uncertainty.

## Business Problem

Intermittent demand, characterized by frequent zero-sales periods and irregular demand occurrences, presents challenges for conventional forecasting methods and inventory planning.

Accurate demand estimation is important for balancing two competing inventory costs:

- Understocking costs caused by unmet demand.
- Overstocking costs caused by excess inventory.

This project explores forecasting and inventory decisions using a data-driven approach.

## Project Objectives

- Analyze historical demand patterns and intermittency.
- Investigate time series characteristics and stationarity.
- Develop and compare statistical forecasting methods.
- Evaluate forecasting performance using rolling-origin backtesting.
- Apply inventory optimization concepts to forecast-based demand scenarios.
- Examine the relationship between forecast performance and inventory decisions.

## Methods

### Exploratory Data Analysis
- Demand pattern visualization
- Zero-demand analysis
- Intermittent demand metrics
- Statistical time series diagnostics

### Forecasting
- Naive forecasting
- Mean baseline
- ARIMA
- Croston's method
- Syntetos-Boylan Approximation (SBA)
- Teunter-Syntetos-Babai (TSB)
- Machine learning models using lag-based features

### Model Evaluation
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Rolling-origin backtesting
- Holdout evaluation

### Inventory Optimization
- Newsvendor model
- Critical fractile
- Underage and overage costs
- Empirical demand scenarios
- Expected inventory cost analysis

## Key Findings

### Demand Analysis
- The selected demand series exhibits intermittent behavior, with approximately 78% of daily observations having zero demand.
- Time series diagnostics suggest that the original series is non-stationary, while first differencing produces a series more consistent with stationarity.
- The demand pattern motivates the evaluation of both conventional time series models and specialized intermittent-demand forecasting methods.

### Forecasting Performance
Rolling-origin backtesting over four validation windows produced the following results:

| Model | Mean MAE | Mean RMSE |
|---|---:|---:|
| SBA (α = 0.10) | 0.8112 | 1.1037 |
| ARIMA(0,1,1) | 0.8138 | 1.1028 |
| Croston (α = 0.10) | 0.8182 | 1.0994 |
| TSB (α = 0.10, β = 0.10) | 0.8363 | 1.1087 |
| Random Forest | 0.8433 | 1.1420 |
| Random Forest + Calendar | 0.8785 | 1.1406 |
| Naive Forecast | 0.9464 | 1.2665 |

- SBA achieved the lowest MAE among the evaluated methods.
- Croston achieved the lowest RMSE.
- Intermittent-demand methods performed competitively against conventional forecasting approaches.
- The evaluated Random Forest model did not demonstrate a clear improvement over statistical forecasting methods.

### Inventory Optimization
- A Newsvendor-based framework was used to investigate inventory decisions under different shortage and excess-stock cost assumptions.
- Historical demand scenarios and forecast-error-based scenarios produced different inventory recommendations.
- In the illustrative cost setting, an order quantity of 23 achieved the lowest empirical cost among the evaluated candidates using historical demand scenarios.
- Higher service levels can require substantially larger inventory quantities and increase excess-stock costs.

### Main Takeaway
Forecasting accuracy alone does not determine the best inventory decision. Effective inventory planning requires combining demand estimates, uncertainty, and the relative costs of shortages and excess inventory.


## Project Structure

    m5-demand-forecasting-optimization/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   └── M5_Forecasting_Inventory_Optimization.ipynb
└── figures/
    ├── 01_demand_pattern.png
    ├── 02_forecasting_comparison.png
    ├── 03_actual_vs_forecast.png
    └── 04_inventory_optimization.png

## Dataset

The project uses the M5 Forecasting Accuracy dataset.

Dataset source:
https://www.kaggle.com/competitions/m5-forecasting-accuracy/data

The raw dataset files are not included in this repository. Please refer to `data/README.md` for download instructions.

## Reproducibility

The analysis is implemented in a Jupyter Notebook.

To reproduce the analysis:

1. Download the required dataset files from Kaggle.
2. Place the files in the `data` directory.
3. Install the required Python packages listed in `requirements.txt`.
4. Open and run the notebook in the `notebooks` directory.

## Limitations

- The detailed analysis focuses on a selected individual demand series rather than the entire retail dataset.
- Inventory cost parameters are illustrative and do not represent actual Walmart operating costs.
- Historical demand and forecast error distributions may not fully represent future demand conditions.

## Future Work

- Extend the analysis to multiple products and hierarchical demand structures.
- Explore probabilistic forecasting and uncertainty quantification.
- Investigate stochastic inventory control and more advanced optimization approaches.
- Develop a reusable Python forecasting and optimization pipeline.


## Visual Results

### 1. Demand Pattern

The daily demand series shows a highly intermittent pattern, with long periods of zero demand and occasional positive sales.

![Demand Pattern](figures/01_demand_pattern.png)

### 2. Forecasting Model Comparison

Rolling-origin backtesting results compare the forecasting performance of statistical and machine learning models using MAE and RMSE.

![Forecasting Model Comparison](figures/02_forecasting_comparison.png)

### 3. Actual vs Forecast

The figure compares actual daily demand with the SBA forecast over the final 28-day holdout period.

![Actual vs SBA Forecast](figures/03_actual_vs_forecast.png)

### 4. Inventory Optimization

The analysis illustrates how order quantity affects expected inventory cost under historical demand distributions and forecast-based scenarios.

![Inventory Optimization](figures/04_inventory_optimization.png)


## Author

Applied Mathematics | Probability and Stochastic Processes | Statistical Modeling | Forecasting | Optimization