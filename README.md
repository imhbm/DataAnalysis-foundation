# Data Analysis with pandas, Matplotlib and Seaborn

A hands-on Jupyter notebook that takes you from building your first DataFrame to exploring real datasets with charts.

**Start here:** [PandaWithMatplotlibAndSeaborn.ipynb](PandaWithMatplotlibAndSeaborn.ipynb)

## What you will learn

### 1. pandas basics

- Create DataFrames: empty, from a dictionary, and from Series
- Inspect them with `dtypes`, `ndim`, `shape`, `size`, `index` and `columns`

### 2. Working with data

- Build new columns from existing ones, and drop columns
- Handle missing values while doing arithmetic (`add` with `fill_value`)
- Transform values with `apply` and `map`

### 3. Combining and summarising

- Merge datasets with inner, outer and cross joins
- Group and aggregate with `groupby`
- Reshape data with `pivot`

### 4. Exploratory data analysis (EDA)

- Tell univariate, bivariate and multivariate analysis apart
- Choose a suitable chart for categorical and time series data
- Summarise a dataset with `info`, `describe` and `value_counts`
- Group ages into brackets with `pd.cut` and compare cholesterol by age and sex

### 5. Visualisation

| Chart | What you practise |
| --- | --- |
| Scatter plot | Age against cholesterol, with styling options |
| Line plot | Monthly airline passengers, including how to fix crowded axis labels |
| Histogram | Age distribution, overlaid and side-by-side comparisons |
| Count plot | Number of customers per payment method |
| Bar plot | Median monthly charges by payment method and billing type |

The notebook also has a visual guide to pie charts, box plots, heat maps, pair plots and area plots. These are shown as pictures for reference, without code.

## Datasets

| File | Contents | Used for |
| --- | --- | --- |
| `heart.csv` | Age, sex, blood pressure, cholesterol and heart disease flag | EDA, scatter plots, histograms |
| `AirPassengers.csv` | Monthly airline passenger counts, starting in 1949 | Line plots and time series |
| `churn_data.csv` | Telecom-style customer contracts, charges and churn | Count and bar plots |
| `GOOGL_prices.csv` | Daily GOOGL open, high, low and close prices (small sample) | Merging |
| `GOOGL_volume.csv` | Daily GOOGL trading volume (small sample) | Merging |

In `heart.csv`, `sex` is coded as `0` for female and `1` for male. The cholesterol column is spelled `cholestrol`, so use that spelling in your code.

## Before you begin

You should be comfortable with basic Python: variables, lists, dictionaries and functions. No previous pandas or charting experience is needed.

## Getting started

You need Python 3 (the notebook was written with 3.11).

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook PandaWithMatplotlibAndSeaborn.ipynb
```

Run Jupyter from this folder so that the notebook can find the CSV files.
