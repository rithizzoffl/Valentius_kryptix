# Interactive Global Markets Dashboard

## Overview

This project turns exploratory analysis of global financial market data into an interactive dashboard. It explores market coverage, price history, trading volume, and daily returns across stock indices, commodities, currencies, and cryptocurrencies.

**Guiding question:** How do different asset types appear in this dataset, and what patterns can we observe in prices, volume, and daily returns?

## Dataset

[Global Financial Markets Dataset (2010–Present)](https://www.kaggle.com/datasets/belbino/global-financial-markets-dataset-2010-present)

The dataset contains **192,010 records and 10 columns**, covering dates from **January 3, 2000, to November 13, 2026**. The notebook uses fields including `date`, `open`, `high`, `low`, `close`, `volume`, `symbol`, `asset_name`, `asset_type`, and `region`.

The CSV is not included in this repository. Download it from Kaggle and place it beside the notebook before running the analysis. Check Kaggle’s current license and attribution requirements when sharing your work.

## Dashboard Charts

The notebook includes five different chart types:

1. **Bar chart — Market coverage by asset type:** compares the number of daily records in each category.
2. **Interactive line chart — Closing price by symbol:** uses a dropdown to select an asset and explore its price history.
3. **Scatter plot — S&P 500 closing price and volume:** explores how closing prices and recorded volume appear together.
4. **Histogram — S&P 500 daily returns:** shows the distribution of daily percentage changes.
5. **Box plot — Daily return spread by asset type:** compares the middle spread of returns across asset categories.

The Plotly charts support hover details and zooming. The line chart includes a symbol selector.

## Key Findings

- The dataset contains 192,010 records and 10 columns, with dates from January 3, 2000, to November 13, 2026.
- No missing values or exact duplicate rows were found.
- Stock indices have the most records; cryptocurrencies have the fewest. The `region` column contains only “Global.”
- S&P 500 daily returns are concentrated near 0%, with a smaller number of large positive and negative movements.
- Cryptocurrency has the widest middle-half return spread, about −1.99% to +2.04%; Currency has the narrowest, about −0.22% to +0.23%.
- The box plot’s displayed range is −50% to +50%. The largest return identified in the data, +354.67% for DOGE-USD on January 28, 2021, is outside that displayed range.

## Project Files

- `interactive_market_dashboard.ipynb` — notebook containing the data preparation, interactive charts, and interpretations
- `README.md` — project description, dataset source, and findings

## Requirements

Install the libraries if needed:

```bash
pip install pandas plotly jupyter
```

## Run the Notebook

1. Download the CSV from the Kaggle dataset page.
2. Place the CSV beside `interactive_market_dashboard.ipynb`.
3. Update the filename in the `pd.read_csv()` cell if needed.
4. Open the notebook in Jupyter and run the cells from top to bottom.
5. Hover over charts, try the symbol dropdown, and use the chart controls to zoom or pan.

## Limitations

This is an exploratory analysis of historical records, not a forecast or a trading strategy. Price scales and recorded volume conventions differ among asset types, so comparisons across them require care. The box plot limits its visible y-axis range, and extreme returns outside that range are not displayed. Visible patterns and associations do not establish causation.
