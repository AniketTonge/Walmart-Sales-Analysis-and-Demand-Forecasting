# Walmart Sales Analysis and Demand Forecasting

## Problem
A retail chain with multiple outlets is struggling to match inventory with demand. This project analyzes weekly sales and forecasts the next 12 weeks for each store.

## Data
`Walmart_DataSet.csv`: 6,435 rows, 8 columns, 45 stores, weekly from 5 Feb 2010 to 26 Oct 2012. Dates are in day-month-year format.

| Column | Description |
|---|---|
| Store | Store number |
| Date | Week of sales |
| Weekly_Sales | Sales for the store that week |
| Holiday_Flag | 1 if holiday week |
| Temperature | Temperature on the day of sale |
| Fuel_Price | Fuel cost in the region |
| CPI | Consumer Price Index |
| Unemployment | Unemployment rate |

## Files
- `Walmart_Capstone.ipynb`: analysis and forecasting
- `Walmart_DataSet.csv`: input data
- `store_forecasts_12_weeks.csv`: forecast output (one column per store)

## How to run
1. Install the libraries:
   ```
   pip install numpy pandas matplotlib seaborn scipy statsmodels jupyter
   ```
2. Keep the notebook and `Walmart_DataSet.csv` in the same folder.
3. Run `jupyter notebook`, open `Walmart_Capstone.ipynb` and choose **Run All**.

Use recent versions of the libraries. The notebook needs SciPy 1.11 or later.

## Method
1. Data quality checks: missing values, duplicates and gaps in weeks
2. Exploratory analysis and per-store outlier detection (IQR)
3. Per-store correlations with unemployment, temperature and CPI, corrected for multiple tests
4. Seasonal decomposition and holiday comparison
5. Store ranking and paired t-test between the best and worst stores
6. Forecasting with Seasonal Naive, Holt-Winters and SARIMA, combined as a simple average

## Key findings
- No missing values. The 300 sales outliers (85% in November and December) were kept.
- 19 stores show a significant negative correlation with unemployment, and 10 a positive one.
- Sales are about 72% above normal in the week before Christmas and 44% above at Thanksgiving.
- Temperature has a weak effect. The effect of CPI differs between stores.
- Top stores: 20, 4, 14, 13 and 2.
- Store 33 is the lowest. Store 20 sells 8.1 times as much.

## Forecast accuracy
Mean absolute percentage error (MAPE) on the last 12 weeks, averaged over stores:

| Model | MAPE |
|---|---|
| Holt-Winters | 3.53% |
| Ensemble (used) | 3.68% |
| Seasonal Naive | 3.87% |
| SARIMA | 4.62% |

The ensemble was chosen because its worst-store error (about 10%) is much lower than Holt-Winters' (about 15%).

## Limitations
- The ensemble was chosen after seeing the test results, so its error may be slightly optimistic.
- The holiday-season check (about 5% error) covers only Seasonal Naive and SARIMA.
- Correlations do not prove cause.
- The data has no store size, inventory or promotion details.

## Recommendations
- Have holiday stock in place before the week before Christmas.
- Reduce replenishment for late December and January.
- Set safety stock per store using forecast error and sales variability.
- Refit the models as new data arrives.
