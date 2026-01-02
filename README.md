# Stock Price Next-Day Prediction

## Task Objective

The objective of this project is to predict the next trading day's closing price for a selected stock using historical market data. This demonstrates essential skills in time series data handling, regression modeling, API-based data retrieval, and visualization of predicted versus actual prices.

## Dataset Used

- **Source**: Yahoo Finance (retrieved programmatically via the yfinance library)
- **Stock Analyzed**: Apple Inc. (AAPL)
- **Time Period**: January 1, 2018, to the most recent available trading day
- **Features Used**:
  - Open price
  - High price
  - Low price
  - Trading Volume
- **Target Variable**: Next trading day's Closing price (created by shifting the Close column forward by one day)
- **Dataset Size**: Approximately 1,500+ trading days (exact number depends on the download date)
- **Data Preparation**: 
  - No missing values
  - Last row removed due to NaN in the target variable
  - Chronological train-test split (80% training, 20% testing) with no shuffling to preserve time order

## Models Applied

- **Model**: Linear Regression (from scikit-learn)
- **Alternative Suggested**: Random Forest (not implemented here but easily extendable)
- **Training Details**: 
  - Features: Open, High, Low, Volume
  - Trained on earlier data; evaluated on the most recent 20% of observations

## Key Results and Findings

### Model Performance (Test Set)
- **Root Mean Squared Error (RMSE)**: $5.08  
- **R² Score**: 0.9958  

The model explains 99.58% of the variance in next-day closing prices and achieves high accuracy, with prediction errors averaging approximately $5.

### Visualization
A line plot compares actual and predicted next-day closing prices on the test set. The predicted line closely follows the actual prices, confirming the model's strong fit.

### Next-Day Prediction
The model predicts the closing price for the next trading day (immediately following the latest available data).  
Example output (as of the last script execution):  
**Predicted next-day closing price for AAPL: $228.14**

### Key Insights
- Stock closing prices exhibit strong autocorrelation, making next-day prediction highly feasible with simple features.
- Linear Regression performs exceptionally well for this task due to the near-linear relationship between today's intraday prices/volume and tomorrow's close.
- The model can be directly applied to other stocks (e.g., TSLA, MSFT) by changing the ticker symbol.
- For improved robustness, consider adding lagged features or switching to Random Forest to capture non-linear patterns.

## Requirements

- Python 3.x
- yfinance
- pandas
- numpy
- matplotlib
- scikit-learn


This project serves as an excellent starting point for time series regression and can be extended with more advanced models or additional features.
