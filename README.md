# Data Analysis with pandas, Matplotlib and Seaborn

Hands-on Jupyter notebooks that take you from building your first DataFrame to exploring real datasets with charts.

## Notebooks

| Order | Notebook | What it covers |
| --- | --- | --- |
| 1 | [PandaWithMatplotlibAndSeaborn.ipynb](notebook/PandaWithMatplotlibAndSeaborn.ipynb) | pandas basics, merging, grouping, EDA and core charts |
| 2 | [understanding_Dataset.ipynb](notebook/understanding_Dataset.ipynb) | A practice analysis of India's 2011 census, district by district |
| 3 | [touristdata.ipynb](notebook/touristdata.ipynb) | Filtering and questioning a dataset of tourist spots in India |

## Repository layout

```text
.
├── README.md
├── data/        CSV datasets
└── notebook/    Jupyter notebooks
```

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

The notebook also has a visual guide to pie charts, box plots, heat maps, pair plots and area plots. These are shown as pictures for reference, without code. The tourist spots notebook draws a heat map in code.

### 6. Analysing a real dataset (census notebook)

- Explore district-level data with `head`, `info` and `describe`
- Map states to regions and compare literacy rates between them
- Find the most and least populated districts with `idxmax` and `idxmin`
- Count districts per state and order the count plot by size
- Reshape data with `melt` to compare SC and ST population percentages in a bar plot
- Plot scatter plots and histograms of district population

### 7. Answering questions about data (tourist spots notebook)

- Count and list unique values with `nunique` and `unique`
- Filter rows on several conditions with `&`, and see why `and` or missing parentheses raise errors
- Match text regardless of case with `str.lower` and `isin`
- Calculate averages and totals, such as the entrance fee budget for a set of places
- Compare median review counts by zone in a bar plot
- Draw a correlation heat map of the numeric columns

Two cells raise errors to show these mistakes, so run this notebook cell by cell: "Run All" stops at the first error.

## Datasets

All files are in the [data/](data/) folder.

| File | Contents | Used for |
| --- | --- | --- |
| `heart.csv` | Age, sex, blood pressure, cholesterol and heart disease flag | EDA, scatter plots, histograms |
| `AirPassengers.csv` | Monthly airline passenger counts, starting in 1949 | Line plots and time series |
| `churn_data.csv` | Telecom-style customer contracts, charges and churn | Count and bar plots |
| `GOOGL_prices.csv` | Daily GOOGL open, high, low and close prices (small sample) | Merging |
| `GOOGL_volume.csv` | Daily GOOGL trading volume (small sample) | Merging |
| `india_census_2011.csv` | District-level population, literacy, work, religion and household figures from the 2011 census | Census analysis |
| `tourist_spots.csv` | Tourist spots in India with zone, state, type, rating, entrance fee and visit time | Filtering and heat map |

In `heart.csv`, `sex` is coded as `0` for female and `1` for male. The cholesterol column is spelled `cholestrol`, so use that spelling in your code.

## Before you begin

You should be comfortable with basic Python: variables, lists, dictionaries and functions. No previous pandas or charting experience is needed.

## Getting started

You need Python 3 (the notebook was written with 3.11).

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

The notebooks load files with paths such as `data/heart.csv`, so they must run with the repository's top folder as the working directory.

`touristdata.ipynb` is the exception: it reads `tourist_spots.csv` without a folder name. Change that line to `pd.read_csv("data/tourist_spots.csv")` before running it.

- **VS Code:** open this folder, set `"jupyter.notebookFileRoot": "${workspaceFolder}"` in your settings, then restart the kernel.
- **Jupyter in the browser:** run `jupyter notebook` from this folder. The kernel starts inside `notebook/`, so add a cell at the top with `%cd ..` and run it once.
