# Task 1 — Sales Data Analysis

## Overview

Task 1 focuses on performing exploratory and business-oriented analysis on the **Sample Superstore** dataset.

The objective was to understand sales performance, profitability, customer segments, product categories, regional performance, seasonality, and the relationship between discounts and profit.

---

## Dataset

The dataset contains:

- **9,994 records**
- **21 original columns**
- Order information
- Customer information
- Geographic information
- Product information
- Sales
- Quantity
- Discount
- Profit

### Date Range

**2014-01-03 → 2017-12-30**

---

## Data Quality

The dataset was checked for:

- Missing values
- Duplicate records
- Invalid quantities
- Invalid sales values
- Invalid discount values
- Data types
- Date consistency

### Results

- Missing values: **0**
- Duplicate rows: **0**
- Quantity ≤ 0: **0**
- Sales ≤ 0: **0**
- Discount > 1: **0**

---

## Key KPIs

| KPI | Value |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Quantity | 37,873 |
| Total Orders | 5,009 |
| Unique Customers | 793 |
| Unique Products | 1,862 |
| Profit Margin | 12.47% |

---

## Major Findings

### Customer Segments

The **Consumer** segment generated the highest sales and profit among the three customer segments.

### Categories

Technology generated the highest category profit.

### Sub-Categories

Phones generated the highest sales among the sub-categories analyzed.

Tables were a major profitability concern, generating substantial sales but an overall loss.

### Regions

The **West** region recorded the highest sales and profit.

### Discounts

The analysis showed a strong negative relationship between higher discounts and profitability.

Several high-discount levels produced negative aggregate profit.

---

## Visualizations

The project includes:

- Yearly sales trend
- Monthly sales trend
- Seasonal sales pattern
- Sales heatmap
- Sales vs profit
- Category performance
- Sub-category profitability
- Discount vs profit

---

## Repository Files

Implementation:

`Task-1-Sales-Data-Analysis/`

Notebook:

`notebooks/sales_data_analysis.ipynb`

Dataset:

`data/Sample - Superstore.csv`

Visualizations:

`outputs/`

Detailed documentation:

`README.md`