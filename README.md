# Sales Forecasting with Facebook Prophet

## Overview
Time series forecasting project that predicts retail sales using Facebook Prophet. Generates 180-day forecasts with confidence intervals for inventory planning and revenue forecasting.

## Technical Stack
- **Python 3.x** - Core language
- **Facebook Prophet** - Time series forecasting
- **Pandas** - Data manipulation
- **Matplotlib** - Visualization
- **Power BI** - Business dashboards

## Project Structure
```
FUTURE_ML_TASK-1/
├── README.md
├── Notebook/
│   └── sales_forecast.ipynb       # Main forecasting notebook
├── Data/
│   ├── Sample - Superstore.csv    # Input: Historical sales data
│   └── sales_forecast.csv         # Output: 180-day forecasts
└── Dashboard/
    └── Sales Forecast.pbix        # Power BI dashboard
```

## Code Explanation

### 1. Install Dependencies
Installs three required Python libraries: Prophet for forecasting, Pandas for data manipulation, and Matplotlib for visualization.

### 2. Import Libraries
Loads the necessary modules into the Python environment to enable data processing, forecasting, and plotting capabilities.

### 3. Load Data
Reads the Sample Superstore CSV file containing ~9,000 sales transactions. Uses `latin1` encoding to handle special characters that might cause errors with standard UTF-8.

### 4. Data Preprocessing
- Converts Order Date column from text to datetime format for time series analysis
- Selects only the required columns (Order Date and Sales)
- Groups transactions by date and sums daily sales totals
- Renames columns to Prophet's required format: `ds` for date, `y` for target value

### 5. Configure Model
Sets up the Prophet model with three seasonality parameters:
- **Yearly seasonality**: Enabled to capture annual patterns (holidays, seasons)
- **Weekly seasonality**: Enabled to capture day-of-week patterns (weekends vs weekdays)
- **Daily seasonality**: Disabled since we're working with daily aggregated data

### 6. Train Model
Fits the Prophet model on historical sales data. The model learns overall trends, seasonal patterns, and identifies changepoints where trends shift direction.

### 7. Generate Forecast
Creates a dataframe extending 180 days into the future and generates predictions. Output includes predicted values (`yhat`), confidence intervals (`yhat_lower`, `yhat_upper`), and trend components.

### 8. Visualize Results
Generates a plot showing:
- Historical actual sales (black dots)
- Predicted sales (blue line)
- Confidence intervals (shaded area showing uncertainty range)

### 9. Export Results
Selects key forecast columns and exports to CSV:
- `ds`: Forecast date
- `yhat`: Predicted sales value
- `yhat_lower`: Lower confidence bound
- `yhat_upper`: Upper confidence bound

## How to Run

1. Install required packages: `prophet`, `pandas`, `matplotlib`
2. Open [Notebook/sales_forecast.ipynb](Notebook/sales_forecast.ipynb) in VS Code or Jupyter
3. Run cells sequentially from top to bottom (Shift + Enter)
4. Output will be saved to [Data/sales_forecast.csv](Data/sales_forecast.csv)

## Model Capabilities
- **Trend Detection**: Identifies long-term sales direction
- **Yearly Seasonality**: Holiday peaks, seasonal dips
- **Weekly Seasonality**: Weekend vs weekday patterns
- **Confidence Intervals**: Uncertainty quantification

## Future Enhancements
- [ ] Add accuracy metrics (MAE, RMSE)
- [ ] Custom holiday effects
- [ ] Product category forecasts
- [ ] Model comparison (ARIMA, LSTM)

## Troubleshooting

**Prophet installation fails:**
```bash
conda install -c conda-forge prophet
```

**Encoding error:**
```python Use conda instead: `conda install -c conda-forge prophet`

**Encoding error:** Try different encoding like `utf-8` or `cp1252` in the read_csv function

**Plot not showing:** Add `%matplotlib inline` magic command at the top of the notebook