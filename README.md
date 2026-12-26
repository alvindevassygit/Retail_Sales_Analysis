# Retail Store Sales Analysis

Data cleaning, exploratory data analysis (EDA), visualization and an insights report for a retail store's transaction log, built in a single Jupyter notebook.

## Overview

A retailer sells eight product categories in-store and online and accepts cash, credit card and digital-wallet payments. Its raw transaction records are incomplete and inconsistent. This project turns that raw log into a clean, validated dataset and answers four business questions:

- Which categories, customers and channels bring in the most revenue?
- How do sales change over time (yearly, monthly, by weekday)?
- Are discounts linked to higher spending?
- How do payment method and sales channel relate to revenue?

## Dataset

- **Source:** Retail Store Sales (*dirty* version), Kaggle
- **File:** `retail_store_sales.csv`
- **Size:** 12,575 transactions × 11 columns
- **Period:** 1 January 2022 to 18 January 2025

| Column | Description |
|---|---|
| `Transaction ID` | Unique transaction identifier |
| `Customer ID` | Customer identifier (25 customers) |
| `Category` | Product category (8 categories) |
| `Item` | Item purchased (200 items) |
| `Price Per Unit` | Unit price (5–41) |
| `Quantity` | Units bought (1–10) |
| `Total Spent` | Price × Quantity |
| `Payment Method` | Cash, Credit Card or Digital Wallet |
| `Location` | Online or In-store |
| `Transaction Date` | Date of the transaction |
| `Discount Applied` | Whether a discount was used |

## Project structure

```
.
├── retail_sales_EDA_with_insights_report.ipynb   # main notebook
├── retail_store_sales.csv                        # raw input (download from Kaggle)
├── retail_store_sales_cleaned.csv                # cleaned output (created by the notebook)
└── README.md
```

## Getting started

### Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab

### Installation

```bash
pip install pandas numpy scipy matplotlib seaborn plotly jupyter
```

### Running

1. Download `retail_store_sales.csv` from Kaggle and place it next to the notebook.
2. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook retail_sales_EDA_with_insights_report.ipynb
   ```
3. Run all cells top to bottom (**Kernel → Restart & Run All**). The cleaned dataset is written to `retail_store_sales_cleaned.csv`.

## Notebook outline

| Part | Content |
|---|---|
| 1. Data loading and overview | Shape, types, summary statistics, unique values, missing values |
| 2. Pre-processing | Duplicates, type fixes, missing-value recovery, validation, derived columns, outliers, aggregation, export |
| 3. Exploratory analysis | Univariate, bivariate and multivariate analysis with hypothesis tests (α = 0.05) |
| 4. Visualizations | Bar, line, donut, histogram, box/violin, scatter, heatmap, interactive Plotly charts and a summary dashboard |
| 5. Insight report | Data quality, significant patterns, correlations, anomalies, conclusions and recommendations |

## Data cleaning summary

- **Duplicates:** none found.
- **Types:** dates parsed to datetime, discount flag to boolean, quantity to integer, low-cardinality text to `category`.
- **Missing prices (609):** recovered exactly as `Total Spent / Quantity`.
- **Missing items (609):** recovered from the unique (Category, Price) → Item mapping.
- **Rows missing both Quantity and Total Spent (604, 4.8%):** dropped.
- **Missing discount flags (~33%):** set to `False`; a sensitivity check confirms the results don't change.
- **Validation:** `Total Spent = Price × Quantity` holds on every row.
- **Outliers:** 60 `Total Spent` values of 410 (41 × 10) flagged by IQR. They are valid sales, so they are kept, flagged in `Is Outlier`, and a capped `Total Spent (Capped)` column is added.
- **Result:** 11,971 rows × 23 columns (95.2% of rows kept).

Derived columns: `Discount Status`, `Year`, `Month`, `Month Name`, `Year-Month`, `Quarter`, `Day of Week`, `Is Weekend`, `Order Size`, `Spend Band`, `Is Outlier`, `Total Spent (Capped)`.

## Key findings

- **Total revenue:** 1,552,071 across 11,971 transactions (mean basket 129.65, median 108.50).
- **Categories:** revenue is evenly spread (11.6%–13.4% each). Butchers leads (≈208k, highest mean basket) and Milk Products trails. Category is the only grouping that significantly changes basket value (ANOVA and Kruskal-Wallis p < 0.001).
- **Drivers of spend:** quantity is the strongest driver (Spearman ρ = 0.74). Price and quantity are unrelated (r = 0.01), so customers buy as many units of expensive items as of cheap ones.
- **Discounts:** no meaningful lift in basket value (130.49 vs 129.23, Cohen's d ≈ 0.01).
- **Channel and payment:** online slightly ahead of in-store (≈791k vs 761k). Payment method and channel are independent.
- **Time:** revenue is flat year to year (510k in 2022, 491k in 2023, 525k in 2024). January is consistently the strongest month.
- **Category trends (2022–2024):** Beverages, Computers, Food and Furniture grew 13%–17%; Electric household essentials (−8.4%), Milk Products and Patisserie declined.
- **Customers:** spending is spread evenly across the 25 customers and depends on how often they buy, not on basket size.

## Recommendations

- Review the discount policy for its effect on margins, and test discounts by segment before changing them.
- Focus growth campaigns on high-value categories and the online channel.
- Investigate the decline in Electric household essentials.
- Plan stock and promotions around the January peak.

## Tech stack

pandas · NumPy · SciPy · Matplotlib · Seaborn · Plotly · Jupyter

## License

The dataset is subject to its Kaggle license. Add your own license for the code.
