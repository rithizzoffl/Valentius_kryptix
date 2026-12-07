NYC Airbnb Data Cleaning

## Overview

This project assesses and cleans the New York City Airbnb Open Data dataset. It documents the decisions made for missing values, duplicate records, inconsistent text formatting, outliers, and categorical encoding.

## Dataset

- **Source:** [New York City Airbnb Open Data — Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)
- **File:** `AB_NYC_2019.csv`
- **Original size:** 48,895 rows × 16 columns
- **Subject:** NYC Airbnb listing activity and metrics for 2019

The CSV is not included in this repository. Download it from Kaggle and place it beside `DataCleaning.ipynb` before running the notebook.

## Cleaning Workflow

1. **Baseline assessment:** recorded the original shape, data types, missing-value counts, duplicate counts, sample rows, and numeric summary statistics.
2. **Duplicates:** checked complete duplicate rows and repeated listing IDs. None were found, so no rows were removed for duplication.
3. **Missing values:**
   - Filled missing `name` and `host_name` values with `Unknown` to retain the listings without inventing names.
   - Filled missing `reviews_per_month` values with `0`. All 10,052 missing values belonged to listings with zero reviews.
   - Created `has_review_history` from `last_review`, then dropped `last_review` rather than inventing dates for listings with no reviews.
4. **Text formatting:** trimmed leading and trailing spaces from 238 values in `name`. No such whitespace was found in the other checked text fields.
5. **Outliers and unusual values:** used the 1.5 × IQR rule to flag unusual numeric values, then reviewed them rather than removing them automatically.
   - Removed 11 listings with a nightly `price` of `$0`, which is invalid for the pricing analysis.
   - Retained high prices and high review/listing counts because they may represent genuine listings or popular hosts.
   - Retained 14 listings with `minimum_nights` above 365 and documented them as unusual rather than assuming they were errors.
6. **Categorical encoding:** one-hot encoded `neighbourhood_group`, `neighbourhood`, and `room_type`, which have no natural order. Kept `has_review_history` as a binary 0/1 feature. Excluded IDs and free-text names from the model-ready feature table.
7. **Before/after comparison:** compared shape, missing values, and numeric summary statistics before and after cleaning.

## Results

| Measure | Before cleaning | After cleaning |
| --- | ---: | ---: |
| Rows | 48,895 | 48,884 |
| Columns in readable cleaned table | 16 | 16 |
| Missing cells in retained columns | 20,141 | 0 |
| Minimum nightly price | $0 | $10 |
| Mean `reviews_per_month` | 1.37 | 1.09 |
| Median `reviews_per_month` | 0.72 | 0.37 |

The 11-row reduction comes from removing listings with zero nightly prices. The `reviews_per_month` summary changed because listings with no reviews were assigned a value of zero. The one-hot encoded feature table has 48,884 rows and 238 numeric columns.

## Files

- `DataCleaning.ipynb` — documented cleaning workflow and before/after comparison
- `README.md` — project overview, decisions, and results

## Requirements

Install the notebook dependencies if needed:

```bash
pip install pandas jupyter
```

## Run the Notebook

1. Download `AB_NYC_2019.csv` from the Kaggle page.
2. Place the CSV beside `DataCleaning.ipynb`.
3. If necessary, update the filename in the `pd.read_csv()` cell.
4. Open the notebook in Jupyter and run all cells from top to bottom.

## Notes and Limitations

IQR fences identify statistical extremes; they do not prove that a value is erroneous. High prices, review counts, host listing counts, and longer minimum stays were retained when no clear error was established. The `last_review` date field was removed after creating a review-history indicator, so the cleaned table does not retain the actual review dates. This is a historical 2019 snapshot, not a description of current NYC listings.
