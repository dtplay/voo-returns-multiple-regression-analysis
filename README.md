# Forecasting VOO Returns: A Predictive Modeling & Backtesting Framework
This project applies statistical modeling to explore whether historical market trends can explain and predict both the daily return magnitude and direction of the Vanguard S&P 500 ETF (VOO).

## Project objective

The aim is to build a multiple linear regression model to analyze short-term VOO return behaviour and evaluate whether the resulting signals add practical value when applied to a simple long-short trading framework.


## Technical Stack & Key Methodology
- **Core Modeling:** Multiple Linear Regression via Ordinary Least Squares (OLS)

- **Statistical Diagnostics:** Multicollinearity validation using Variance Inflation Factors (VIF), Residual Analysis and Assumption Checks

- **Feature Engineering:** Technical indicators including Lagged Returns, Rolling Moving Averages (MA_5), and Rolling Volatility (Vol_5)

- **Strategy Evaluation:** Chronological train/test data splitting, Sharpe Ratio calculation, and Max Drawdown tracking

- **Tools Used:** Python, pandas, NumPy, statsmodels, scipy, seaborn, matplotlib

## What is included

- `voo_returns_multiple_regression.ipynb` — the primary Jupyter notebook containing the full analysis, visualizations, and code.
- Existing `.csv` dataset already included in the repository for reproducibility.

## Analytical workflow

- **Data Preparation:** Data loading, cleaning, and daily return construction.

- **Feature Engineering:** Designing predictors to capture trend, momentum, and volatility.

- **Exploratory Data Analysis (EDA):** Feature distribution checks and predictor redundancy assessment.

- **Model Building & Diagnostics:** Fitting the OLS framework and conducting VIF checks and residual diagnostics.

- **Backtesting:** Chronological validation comparing a simple directional long-short strategy against a baseline buy-and-hold benchmark.

- **Risk Assessment:** Performance evaluation utilizing Sharpe ratios and drawdown curves.

## What the notebook examines

- **Predictor Interdependence:** Identifying overlapping features to prevent regression instability.

- **Model Explanatory Power:** Testing whether combining these features actually helps predict market moves, or if the market's random daily noise is too strong to see a clear pattern.

- **Residual Behaviour:** Ensuring OLS assumptions hold up to support cautious, mathematically sound model interpretations.

- **Out-of-Sample Performance:** Validating the strategy on unseen test data.

## How to run

1. Make sure the existing CSV file remains in the `data` folder.
2. Open the notebook and run the cells from top to bottom:
   `voo_returns_multiple_regression.ipynb`

## Notes

- **Reproducibility:** All data is packaged locally; no external API downloads or tokens are required.
- **Scope:** The long-short strategy functions strictly as an evaluation layer to test model utility rather than a production-ready, high-frequency trading system.